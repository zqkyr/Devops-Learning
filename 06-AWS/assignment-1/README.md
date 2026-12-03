# AWS VPC Lab - Revision Notes

## IPv4 and CIDR

- An IPv4 address has 32 bits, split into four 8-bit groups called octets.
- Written as four numbers separated by dots: `192.168.1.10`.
- Each number ranges from 0 to 255.
- An address contains a network part and a host part.
- The CIDR prefix tells us how many bits identify the network.
- An IP address alone does not tell us its network; we need the prefix or subnet mask too.

| Address | Network part | Host part | Network address |
|---|---|---|---|
| `192.168.1.10/16` | `192.168` | `1.10` | `192.168.0.0/16` |
| `192.168.1.10/24` | `192.168.1` | `10` | `192.168.1.0/24` |

- `/16` = first two octets fixed: 8 + 8 = 16 bits.
- `/24` = first three octets fixed: 8 + 8 + 8 = 24 bits.
- Find the network address by setting the host bits to zero.
- This identifies the network; it does not change the device's IP.
- Other prefixes can split inside an octet.
- Bigger prefix number = smaller address range.
- `/32` identifies exactly one IPv4 address.

## 1. VPC and Subnets

- Created a custom VPC: `10.0.0.0/16`.
- This chooses the overall private IPv4 address range.
- First two numbers stay fixed: `10.0`.
- Last two numbers can each range from 0 to 255.
- Full range: `10.0.0.0` to `10.0.255.255`.
- Total: 65,536 addresses, not all available for instances.

### Our subnet layout

| Resource | CIDR | Full address range |
|---|---|---|
| VPC | `10.0.0.0/16` | `10.0.0.0` to `10.0.255.255` |
| Public subnet | `10.0.2.0/24` | `10.0.2.0` to `10.0.2.255` |
| Private subnet | `10.0.1.0/24` | `10.0.1.0` to `10.0.1.255` |

- A subnet is a smaller address range inside the VPC.
- Its entire range must fit inside the VPC's range.
- Subnets in the same VPC cannot overlap.
- Giving both subnets the same CIDR would be rejected.
- A `/24` contains 256 total addresses, including reserved addresses.

### Public vs private

- The CIDR and subnet name do not make a subnet public or private.
- A public subnet has a route directly to an Internet Gateway.
- A private subnet has no direct route to an Internet Gateway.
- A private subnet can use a NAT Gateway for outbound internet access.
- The assignment calls the subnet "public" before routing is configured because that is its intended role.

## 2. Internet Gateway, Elastic IP and NAT Gateway

### Internet Gateway (IGW)

- Created an IGW and attached it to the VPC.
- Attachment makes it available to the VPC.
- The public subnet also needs a route pointing to it.
- An EC2 instance needs a public IPv4 address and suitable security rules for direct IPv4 internet communication.

### Elastic IP (EIP)

- A public IPv4 address reserved in your AWS account.
- Allocate = reserve it.
- Associate = connect it to a resource.
- Allocating one does not automatically give instances internet access.
- Can be used with an EC2 instance or a public NAT Gateway.
- In this assignment, it belongs to the NAT Gateway.
- The public EC2 uses its own automatically assigned public IP.

### NAT Gateway

- Created a public NAT Gateway in the public subnet.
- Assigned the Elastic IP to it.
- Private instances use it to initiate connections to the internet.
- External services see the NAT Gateway's Elastic IP.
- Replies are forwarded back to the private instance.
- It does not provide unsolicited inbound access to private instances.

### Why the NAT Gateway needs a public address

- Private IPs such as `10.0.1.72` cannot serve as return addresses on the public internet.
- NAT translates the source address and tracks connections.
- For AWS public NAT Gateways, the public address is an Elastic IP.
- NAT as a general concept does not inherently require an Elastic IP specifically.

### Traffic paths

- Public EC2 -> IGW -> internet.
- Private EC2 -> NAT Gateway -> IGW -> internet.
- Public EC2 -> private EC2 uses internal VPC routing.
- SSH between the instances does not go through NAT.

## 3. Route Tables

- A route has:
  - Destination: where the packet is trying to go.
  - Target: where to send it next.
- Each subnet uses its associated route table.
- More specific matching routes take priority.

### Public route table

| Destination | Target |
|---|---|
| `10.0.0.0/16` | Local |
| `0.0.0.0/0` | Internet Gateway |

### Private route table

| Destination | Target |
|---|---|
| `10.0.0.0/16` | Local |
| `0.0.0.0/0` | NAT Gateway |

- Associate each route table with its intended subnet.
- Keep the local route for traffic inside the VPC.
- `0.0.0.0/0` means all IPv4 destinations.
- It is the default route: used when no more specific route matches.
- Both tables use the same default destination, but different targets.
- Write `0.0.0.0/0`, not just `0.0.0.0`.

Example:
- Destination `10.0.1.72` matches the local VPC route.
- Destination `8.8.8.8` uses the default route in this lab.

## 4. EC2 Instances

| Setting | Public EC2 | Private EC2 |
|---|---|---|
| VPC | Custom VPC | Same custom VPC |
| Subnet | `10.0.2.0/24` | `10.0.1.0/24` |
| Auto-assign public IP | Enabled | Disabled |
| Security group | Public EC2 SG | Private EC2 SG |
| Key pair | `vpc-lab-key` | `vpc-lab-key` |

- Launched separately because their network settings differ.
- Both can run at the same time.
- Public EC2 has both a private IP and a public IP.
- Private EC2 has no public IP and uses NAT for internet access.
- Reused the existing security groups when replacing instances.

### Subnet missing from the launch screen

- The subnet dropdown only shows subnets inside the selected VPC.
- The default VPC was selected initially.
- Select the custom VPC first, then its subnet.

## 5. Security Groups

### Public EC2 SG

| Inbound type | Port | Source |
|---|---|---|
| SSH | TCP 22 | My public IP `/32` |
| HTTP | TCP 80 | My public IP `/32` |

- "My IP" means the public IP AWS detects for your connection.
- If that IP changes, update the rules.
- HTTP access is restricted to your IP for this assignment.
- HTTPS uses TCP 443 and was not required.
- Opening a port does not install or start a service.
- HTTPS also needs TLS configured on the service.

### Private EC2 SG

| Inbound type | Port | Source |
|---|---|---|
| SSH | TCP 22 | Public EC2's security group |

- Created a separate security group for the private instance.
- Set the SSH source to Custom and selected the public EC2 SG.
- Referencing a group allows matching traffic from instances using that group over their private IPs.
- It does not copy the referenced group's rules.
- The private instance does not need an inbound SSH rule from my home public IP.

### Bastion host

- The public EC2 acts as the bastion: the machine used to reach the private EC2.
- Connection path: laptop -> public EC2 -> private EC2.
- A bastion provides administrative access.
- A NAT Gateway provides outbound network translation.

## 6. SSH Key Pairs

- Security group = can the connection reach SSH?
- Key pair = can the user authenticate?
- Public key is placed on the instance.
- Private key stays on the laptop.
- SSH proves possession of the private key without sending it to the server.
- The same key pair can be used for both instances in this lab.
- Key pair name: `vpc-lab-key`.
- Downloaded private key: `vpc-lab-key.pem`.
- No need to open the PEM file in a Mac app.
- A display error when opening it does not by itself mean the key is broken.
- Do not share or commit the private key.

### Missing key pair at launch

- Creating a key pair afterwards does not automatically install it on an existing instance.
- We replaced the fresh lab instances and selected a key pair.
- Replacement was the simplest option here; recovery methods also exist.

### Restrict the private key's permissions

```bash
chmod 400 ~/Downloads/vpc-lab-key.pem
```

- Owner can read the file; other users have no permissions.
- SSH can reject a private key with overly open permissions.

## 7. Connectivity Tests

### Test 1: Laptop -> public EC2

Run from the Mac:

```bash
ssh -i ~/Downloads/vpc-lab-key.pem ec2-user@PUBLIC_IP
```

- `-i` selects the private key.
- `ec2-user` is the username for our Amazon Linux instances.
- `PUBLIC_IP` is the public EC2's public IPv4 address.
- First connection asks whether to trust the server's host key.
- The server host key identifies the server; it is separate from the login key pair.

Result:
- SSH worked.
- Public EC2's private IP was `10.0.2.33`.
- Commands at the remote prompt run on EC2.
- `exit` returns to the Mac.

### Test 2: Laptop -> bastion -> private EC2

Run from the Mac:

```bash
ssh -i ~/Downloads/vpc-lab-key.pem \
  -o 'ProxyCommand=ssh -i ~/Downloads/vpc-lab-key.pem -W %h:%p ec2-user@PUBLIC_IP' \
  ec2-user@10.0.1.72
```

- Replace `PUBLIC_IP` with the public EC2's current public IP.
- ProxyCommand opens the connection through the bastion.
- `-W %h:%p` forwards to the target host and port.
- Both SSH connections use the key stored on the Mac.
- No need to copy the private key onto the bastion.
- This uses the same jump-host idea as ProxyJump.

Result:
- SSH to the private instance worked.
- Private EC2's IP was `10.0.1.72`.

### Test 3: Private EC2 -> internet

Run inside the private EC2:

```bash
curl -4 https://checkip.amazonaws.com
```

- `-4` uses IPv4.
- Returns the public source IP seen by the external service.
- Expected result: NAT Gateway's Elastic IP.

Result:
- Outbound internet access worked.
- Matching the returned IP to the NAT EIP verifies the expected outbound path.

### Remaining validation

- HTTP was not tested in this chat.
- A web server must be running on port 80 before an HTTP request can succeed.
- Successful allowed connections do not alone prove every unwanted connection is blocked.

## 8. Cleanup

- Delete the NAT Gateway.
- After deletion completes, release its Elastic IP.
- Terminate both EC2 instances.
- Check for leftover EBS volumes and any lab snapshots.
- Delete only resources and data no longer needed.

Remember:
- Stopping EC2 does not stop NAT Gateway charges.
- Stopped EC2 instances can still have storage charges.
- Allocated public IPv4 addresses can incur charges.
- Terminated instances and deleted gateways may remain visible temporarily.
- Check the State column instead of assuming visibility means they are still running.
- If NAT deletion is greyed out, select its checkbox and check its state.
- Existing usage charges remain after cleanup.
- VPCs, subnets, route tables, security groups, key pairs and an attached IGW have no hourly charge themselves.

## Must Remember

- Prefix = how much of the address identifies the network.
- Subnet ranges sit inside the VPC range and cannot overlap.
- Routing determines whether a subnet is public or private.
- Public EC2 uses its own public IP through the IGW.
- Private EC2 uses the NAT Gateway's Elastic IP for outbound internet.
- Route tables choose the path; security groups allow traffic; SSH keys authenticate.
- Exact SSH options and awkward CIDR calculations can be looked up.