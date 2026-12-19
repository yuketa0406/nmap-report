Nmap Network Scanning and Security Analysis:

1. Objective:
The objective of this practical is to identify open ports and the services running on a target system using Nmap (Network Mapper).
The assessment is performed in a controlled home lab environment using Metasploitable, an intentionally vulnerable operating system designed for cybersecurity learning and practice.
The objective is to scan the target system, identify open ports, detect the services and their versions, analyse the potential security risks associated with the exposed services, and recommend appropriate security measures to reduce those risks.


3. Lab Setup:
The practical was conducted in a virtual lab environment using VMware. Both Kali Linux and Metasploitable were installed and executed as virtual machines within VMware.
- Attacker Machine: Kali Linux, used to perform network scanning and security assessment.
- Target Machine: Metasploitable, an intentionally vulnerable Linux system used for cybersecurity practice.
- Virtualisation Platform: VMware, used to run both operating systems as virtual machines.
- Network Configuration: NAT and Host-Only network modes were configured. NAT provides network connectivity, while Host-Only allows communication between the virtual machines within an isolated virtual network.
- IP Address Identification: The ifconfig command was used on Metasploitable to identify its IP address. The IP address of Kali Linux was also checked to verify the network configuration and connectivity between the two systems.
- Scanning Tool: Nmap (Network Mapper), used to identify open ports, running services, and potential security concerns.


3. Scans Performed:
Three Nmap scans were performed to identify the open ports, detect service versions, and gather additional information about the target system.

    TCP SYN Scan (-sS)
    Command:
    sudo nmap -sS <target-IP>
    The TCP SYN scan is used to identify open TCP ports without completing the full TCP three-way handshake. Nmap sends a SYN packet to the target and analyses its response to determine the port's state. This helps identify open ports without establishing a complete TCP connection.
    
    Service Version Detection (-sV)
    Command:
    nmap -sV <target-IP>
    This scan is used to identify the services running on open ports and determine their software versions. It helps understand which applications are running on the target system and identify potentially outdated software that may require security updates.
    
    Aggressive Scan (-A)
    Command:
    nmap -A <target-IP>
    The aggressive scan gathers additional information about the target system. It includes operating system detection, service version detection, default script scanning, and traceroute. This provides a more detailed overview of the target system and its running services.
    
    Saving Scan Results:
    The scan results were saved in text files using the -oN option, which stores the output in normal, human-readable format.
    nmap -sS -oN syn_scan.txt <target-IP>

4. Port Analysis and Security Findings:

| Port | Service / version | What it does | Risk | Suggested fix |
|---|---|---|---|---|
| 21/tcp | ftp | FTP stands for File Transfer Protocol. It is used to transfer files between a client and a server over a network. | Unauthorized access, outdated software, malicious file transfer, unencrypted file. | We need to disable the FTP if it is unnecessarily used. We have to upgrade the software. We must use secure file transferring such as SSH file transfer protocol, and then we need to restrict unauthorized access, network access, and then we have to implement access control. |
| 22/tcp | SSH – OpenSSH 4.7p1 | SSH (Secure Shell) allows administrators to remotely access and manage another computer securely. It provides encrypted communication between the client and server. | Weak passwords can make accounts vulnerable to unauthorised access. Outdated SSH software may contain known security vulnerabilities. Poorly configured authentication may allow unauthorised users to access the system. Compromised administrator credentials can expose the entire system. | Upgrade OpenSSH to a supported, patched version. Use strong authentication and SSH keys. Disable root login over SSH where appropriate. Restrict SSH access to authorised users and networks. Monitor authentication logs for suspicious activity. |
| 23/tcp | Telnet – Linux telnetd | Telnet is a remote access protocol that allows users to connect to another computer through a command-line interface. It enables remote execution of commands and system administration. | Telnet does not encrypt communication. Usernames and passwords can be exposed during transmission. Attackers monitoring the network may obtain sensitive information. Unauthorised access may occur if authentication is weak. | Disable Telnet if it is not required. Replace Telnet with SSH. Restrict remote administration to trusted networks. Monitor remote login attempts. |
| 25/tcp | SMTP – Postfix smtpd | SMTP (Simple Mail Transfer Protocol) is used to send emails between mail servers and from email clients to mail servers. It handles outgoing email communication. | An incorrectly configured mail server may become an open relay, allowing unauthorised email forwarding. Weak authentication may allow unauthorised email access or abuse. Lack of encryption can expose email communication. Poor security configurations can contribute to spam and email spoofing. | Configure SMTP authentication. Disable unauthorised open mail relay. Enable TLS encryption. Apply anti-spam and anti-spoofing protections. Keep Postfix updated. |
| 53/tcp | DNS – ISC BIND 9.4.2 | DNS (Domain Name System) translates human-readable domain names into IP addresses. For example, it helps a computer find the IP address associated with a website name. | Improperly configured DNS zone transfers may expose internal DNS records. Outdated DNS software may contain security vulnerabilities. DNS servers may be abused for amplification attacks. Incorrect DNS configurations may expose internal network information. | Upgrade BIND to a supported version. Restrict zone transfers to authorised secondary DNS servers. Configure DNS access controls. Disable unnecessary recursive queries on publicly accessible authoritative servers. Monitor DNS traffic and logs. |
| 80/tcp | HTTP – Apache httpd 2.2.8 | HTTP (Hypertext Transfer Protocol) is used to transfer website content between web servers and browsers. It allows users to access web pages and web applications. | HTTP does not encrypt communication. Attackers may intercept sensitive information transmitted through the connection. Outdated Apache versions may contain known vulnerabilities. Misconfigured web directories may expose sensitive files. Poorly secured web applications may be vulnerable to attacks. | Upgrade Apache to a supported, patched version. Configure HTTPS using TLS certificates. Disable unnecessary modules and services. Restrict access to sensitive directories. Regularly update and test web applications. |
| 111/tcp | RPCbind – RPC version 2 | RPCbind is used to map Remote Procedure Call (RPC) services to their network port numbers. It helps systems identify which port a particular RPC service is listening on. | May expose information about available RPC services. Unnecessary RPC services may increase the attack surface. Improperly configured RPC services may allow unauthorised access to network resources. | Disable RPCbind if it is not required. Restrict access to trusted systems. Disable unnecessary RPC services. Configure firewall rules to limit access. Keep RPC-related software updated. |
| 139/tcp | NetBIOS Session Service – Samba smbd | NetBIOS Session Service allows computers to establish communication sessions over a network. It is commonly associated with Windows file and printer sharing. | Unauthorised access to shared folders. Exposure of sensitive information through improperly configured sharing. Weak authentication may allow unauthorised users to access network resources. Outdated Samba versions may contain security vulnerabilities. | Disable NetBIOS if it is not required. Restrict access to authorised networks. Configure strong authentication. Review shared folder permissions. Update Samba to a supported version. |
| 445/tcp | SMB – Samba smbd 3.X–4.X | SMB (Server Message Block) is a network protocol used for sharing files, folders and printers between computers. It also supports communication with shared network resources. | Unauthorised access to shared files and folders. Weak permissions may expose confidential information. Outdated SMB implementations may contain security vulnerabilities. Misconfigured SMB services can increase the risk of malware spreading across a network. | Disable SMB if it is not required. Disable outdated SMBv1 where possible. Restrict access to authorised systems. Enforce strong authentication and appropriate permissions. Keep Samba updated. |
| 1524/tcp | Bindshell (Metasploitable root shell) | A shell allows someone to interact with the operating system by entering commands. This particular service on Metasploitable exposes a shell with root-level privileges, meaning it has the highest level of access to the system. | Someone who gains access may have full control over the system. They could view, modify, or delete important files. They could change system settings or affect other services. It creates a critical security risk if exposed to an untrusted network. | Disable and remove the bindshell service if it is not required. Block access to port 1524 using firewall rules. Restrict network access to trusted systems. Check system logs and accounts for signs of unauthorised access. If compromise is suspected, rebuild the system from a trusted backup or clean installation. |
| 2049/tcp | NFS – Network File System, versions 2–4 | NFS allows computers to access files and directories stored on another computer as though they were available locally. It is commonly used in Unix and Linux environments for network file sharing. | Unauthorised users may access shared directories. Improper export permissions may expose confidential files. Incorrect access controls may allow unwanted file modifications. Sensitive information may be exposed through network shares. | Disable NFS if it is not required. Restrict NFS exports to authorised clients. Configure appropriate file permissions. Use secure NFS configurations and authentication. Keep NFS software updated. |


5. Top Three Security Concerns:
Based on the identified open ports and services, the following three security concerns were considered the most significant.

1. Port 1524 – Bindshell (Metasploitable Root Shell)
- Risk: The bindshell service exposes a shell with root-level privileges. If an unauthorised person gains access, they may obtain extensive administrative control over the target system. This could allow them to modify or delete stored data, change system configurations, and affect other services.
- Recommended Fix: The bindshell service should be disabled and removed if it is not required. Access to port 1524 should also be restricted using firewall rules to prevent unauthorised connections.
2. Port 23 – Telnet
- Risk: Telnet is used for remote login and command-line access. However, it does not automatically encrypt the communication between the client and server. As a result, login credentials and transmitted information may be exposed if someone can monitor the network traffic.
- Recommended Fix: Telnet should be disabled if it is not required and replaced with SSH, which provides encrypted remote communication. Access to remote administration services should also be restricted to trusted systems.
3. Port 21 – FTP (vsftpd 2.3.4)
- Risk: FTP (File Transfer Protocol) is used to transfer files between systems. Traditional FTP does not encrypt login credentials or transferred data by default. Additionally, outdated FTP software may contain known security vulnerabilities, potentially increasing the risk of unauthorised access or data exposure.
- Recommended Fix: Traditional FTP should be replaced with SFTP or properly configured FTPS for secure file transfers. The outdated FTP software should also be upgraded to a trusted, supported version, and access permissions should be restricted.


6. Conclusion:
This practical provided an understanding of network scanning and basic security assessment using Nmap in a controlled virtual lab environment. By performing TCP SYN, service version detection, and aggressive scans, the open ports and services running on the Metasploitable system were identified and analysed. The assessment helped identify security concerns associated with exposed services, particularly the root bindshell, Telnet, and FTP. Appropriate security recommendations were also provided, including disabling unnecessary services, restricting network access, replacing insecure protocols, and updating outdated software. Overall, this practical helped develop an understanding of how network scanning can be used to identify exposed services and improve system security.
