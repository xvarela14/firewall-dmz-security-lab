# Firewall Implementation and DMZ Security Lab

## Project Overview
Designed and implemented a simulated perimeter security architecture using Cisco Packet Tracer and a Cisco ASA 5505 firewall. The project demonstrates network segmentation, DMZ configuration, static routing, access control, firewall policy enforcement, and network troubleshooting.

## Tools and Technologies
- Cisco Packet Tracer
- Cisco ASA 5505 Firewall
- Cisco 2911 Router
- Cisco 2960 Switches
- Cisco IOS
- Access Control Lists (ACLs)
- VLANs
- Static Routing
- TCP/IP
- HTTP
- ICMP

## Network Topology

![Network Topology](00-Network-Topology.png)

## Network Architecture

The network consists of three security zones:

| Security Zone | VLAN | Network | Gateway | Security Level |
|---|---|---|---|---|
| Inside | 1 | 192.168.10.0/24 | 192.168.10.1 | 100 |
| Outside | 2 | 198.51.100.0/24 | 198.51.100.2 | 0 |
| DMZ | 3 | 192.168.20.0/24 | 192.168.20.1 | 50 |

## IP Addressing

| Device | IP Address | Default Gateway |
|---|---|---|
| External-PC | 203.0.113.10 | 203.0.113.1 |
| Internal-PC1 | 192.168.10.10 | 192.168.10.1 |
| Internal-PC2 | 192.168.10.11 | 192.168.10.1 |
| DMZ-Web-Server | 192.168.20.10 | 192.168.20.1 |

## 1. Router Configuration

Configured the ISP router interfaces to establish connectivity between the external network and perimeter firewall.

![ISP Router Configuration](01-ISP-Router-Configuration.png)

## 2. Firewall Configuration

Configured three VLAN interfaces on the Cisco ASA 5505 firewall with separate security levels and physical interface assignments.

![Firewall VLAN Configuration](02-Firewall-VLAN-Configuration.png)

## 3. Static Routing

Configured static routes on the ISP router and a default route on the ASA firewall.

Verified routing between the external network and firewall-managed networks.

![Static Routing Configuration](03-Static-Routing-Configuration.png)

## 4. Troubleshooting and Resolution

During connectivity testing, external users successfully accessed the DMZ web server, but internal users experienced HTTP request timeouts.

Investigated the issue using:
- Firewall access list hit counters
- Interface configuration
- Routing tables
- Packet Tracer Simulation Mode
- OSI Model packet inspection

Identified that the simulated ASA firewall dropped return traffic from the DMZ server to the internal network because of the configured no-forward interface restriction.

Revised the security policy to maintain isolation between the internal and DMZ networks while preserving authorized external HTTP access.

![DMZ Troubleshooting](04-DMZ-Restriction-Troubleshooting.png)

## 5. Firewall Access Control

Implemented extended access control lists to allow authorized HTTP traffic to the DMZ web server and restrict communication between security zones.

![Firewall ACL Configuration](05-Firewall-ACL-Configuration.png)

## 6. Security Policy Testing

| Source | Destination | Traffic | Expected Result | Actual Result |
|---|---|---|---|---|
| Outside | DMZ | HTTP | Allow | Passed |
| Outside | Internal | ICMP | Deny | Passed |
| Outside | DMZ | ICMP | Deny | Passed |
| Internal | DMZ | HTTP | Deny | Passed |
| Internal | Internal | ICMP | Allow | Passed |
| DMZ | Internal | ICMP | Deny | Passed |

### External HTTP Access Allowed

![External HTTP Access](06-External-HTTP-Access-Allowed.png)

### Unauthorized External Traffic Denied

![External Traffic Denied](07-External-Traffic-Denied.png)

### Internal DMZ Access Denied

![Internal DMZ Access Denied](08-Internal-DMZ-Access-Denied.png)

### Internal Network Communication Allowed

![Internal Connectivity](09-Internal-Connectivity-Allowed.png)

### DMZ-to-Internal Communication Denied

![DMZ Internal Access Denied](10-DMZ-Internal-Access-Denied.png)

## 7. Skills Demonstrated

- Network security architecture
- Firewall configuration and administration
- DMZ implementation
- Network segmentation
- Cisco ASA configuration
- Static routing
- Extended access control lists
- TCP/IP traffic analysis
- Security policy enforcement
- Network troubleshooting
- OSI Model packet inspection
- Technical documentation

## Project Files

[Download Cisco Packet Tracer Lab](Firewall-DMZ-Security.pkt)

## Project Limitations

- The network was implemented in a simulated lab environment.
- The security policy was adapted to the ASA 5505 forwarding behavior observed in Packet Tracer.
- HTTP was intentionally used for functional testing. HTTPS would be preferable in a production environment.
- Security verification was limited to the documented traffic tests.
- NAT, intrusion prevention, and production-grade firewall auditing were outside the scope of this project.

## Conclusion

Successfully designed, configured, and tested a segmented network protected by a Cisco ASA firewall. Verified six security policy tests, maintained authorized external access to the DMZ web server, restricted unauthorized traffic, and resolved connectivity issues through structured troubleshooting.

## Authorization

All configurations and security testing were conducted within an authorized Cisco Packet Tracer simulation.
