# University-Network

**Course:** Computer Networks (CSE405)  
**Institution:** East West University  
**Semester:** Fall 2025  

## Project Overview
**Title:** A full-fledged network for the University of Scholars with multiple subnets.

This project involves the design and implementation of a robust, scalable enterprise network for the **University of Scholars**. The university requires a complex infrastructure to support academic, administrative, and business processes across five distinct campuses. The network is designed to facilitate seamless communication between departments, centralized server access, and both wired and wireless internet connectivity for students and staff.

## Key Features & Objectives
- **Centralized Management:** Utilizing a single server room (Campus 1) for DHCP, DNS, and Web hosting to streamline administration.
- **Scalability:** Implementing an efficient IP addressing scheme to accommodate future growth in student and device numbers.
- **Reliability:** Employing OSPF (Open Shortest Path First) dynamic routing to ensure fault tolerance and efficient data path selection.
- **Accessibility:** Providing both wired and wireless access for diverse end-user devices across all campuses via Access Points and Switches.

## Design Specifications

### 1. Topology & Physical Design
The network follows a **star/mesh hybrid topology** consisting of five routers (Cisco 2911) connected via Serial DCE/DTE links in a pentagon configuration. Each router serves as the gateway for its respective campus LAN, which utilizes Cisco 2960 switches for end-device connectivity.
- **Server Room:** Located at Campus 1, hosting DHCP, DNS, and Web Servers.
- **Wireless:** Each campus includes an Access Point to support wireless hosts (Smartphones/Laptops).

### 2. IP Addressing Scheme
To meet the requirement of Class A addressing, the `10.0.0.0/8` private network was subnetted.
- **Campus LANs:** Assigned `/16` subnets (e.g., `10.1.0.0/16`) to allow for up to 65,534 hosts per campus, ensuring massive scalability.
- **Serial Links:** Assigned `/30` subnets (e.g., `10.10.10.0/30`) to conserve IP addresses, using only 2 usable IPs per point-to-point link.

### 3. Routing & Protocols
- **OSPF:** Configured as the dynamic routing protocol (Area 0) to share routes between all campuses automatically.
- **DHCP Relay:** A single DHCP server is used. The `ip helper-address` command was implemented on all client-facing router interfaces to forward broadcast requests to the central server.

## Future Scalability
The network is designed with significant room for expansion:
1. **IP Addressing:** We utilized a `/16` subnet mask for campus LANs. This allows for over 65,000 hosts per campus, easily accommodating future IoT devices, student laptops, and lab equipment without needing to re-IP the network.
2. **Modular Routing:** The use of OSPF allows for the addition of new routers (e.g., a "Campus 6") without manually updating the routing tables of existing devices. The new router would simply neighbor up and exchange routes automatically.
3. **Wireless Growth:** The current Access Point setup can be expanded into a Wireless Mesh Network (WMN) by adding more APs to the existing switches to cover dead zones in larger campus buildings.

## Limitations
- **Hardware Constraints:** The simulation uses generic router modules. In a real-world scenario, redundancy would require dual ISPs or backup power systems, which are outside the current scope.
- **Single Point of Failure:** While OSPF provides routing redundancy, the single DHCP/DNS server model creates a potential bottleneck if the Server Room link fails.

## Repository Contents
- **`University-Network.pkt`**: The main Cisco Packet Tracer simulation file containing the fully configured network topology.
- **`University-Network-Report.pdf`**: The detailed project report including design specifications, configuration commands, routing tables, and network diagrams.

## How to Run
1. Open Cisco Packet Tracer.
2. Load the `University-Network.pkt` file.
3. Allow a few moments for OSPF routing tables to converge and STP to transition switch ports to a forwarding state.
4. Test connectivity by pinging between different campus PCs or accessing the central Web Server from any campus device.
