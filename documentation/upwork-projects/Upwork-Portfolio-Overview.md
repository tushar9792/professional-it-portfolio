# Upwork Portfolio & Technical Project Overview

**Portfolio owner:** Tushar Naxane  
**Upwork profile / portfolio reference:** [View Upwork profile and portfolio](https://www.upwork.com/freelancers/~01e108cee2470a7062?p=2122137294071812096)  
**GitHub portfolio:** https://github.com/tushar9792/professional-it-portfolio

## Overview

This document brings together selected technical case studies prepared for portfolio presentation. The work covers cloud security operations, identity and access management, Microsoft 365 administration, Linux systems administration, virtualisation, and network troubleshooting.

The linked Upwork page is included as the external profile reference. This document's technical summaries are based on the project PDFs supplied for this portfolio; it does not claim details from the Upwork page that could not be independently retrieved.

## Selected project work

### 1. Microsoft Sentinel — Entra ID role and licence change alerting

**Focus:** Cloud security operations and identity-change monitoring.

The case study describes an alerting workflow built around Microsoft Sentinel, Microsoft Entra ID audit logs, scheduled KQL analytics rules, automation rules, and an Azure Logic Apps playbook. The detection logic covers directory-role assignments and Microsoft 365 licence changes. Incidents are enriched with the affected identity, initiating actor, and role or licence details, then passed to an email-notification workflow.

**Skills and technologies**
- Microsoft Sentinel and Microsoft Defender unified portal
- Microsoft Entra ID audit logs
- Kusto Query Language (KQL)
- Scheduled analytics and incident automation
- Azure Logic Apps and email connector integration
- Troubleshooting connector permissions, dynamic alert fields, and audit-log ingestion delays

**Evidence and scope:** The supplied case study documents the configuration approach, KQL examples, troubleshooting, and reported test outcomes. Workspace and resource identifiers have been removed from the public copy, and the email recipient field in the workflow screenshot has been masked.

[Open the Sentinel / Entra ID SOAR case study](./Sentinel_EntraID_SOAR_Project_REDACTED.pdf)

### 2. Microsoft Entra ID and Microsoft 365 IAM

**Focus:** Identity lifecycle, authentication, authorisation, and collaboration security.

The case study presents a practical small-business IAM design using Microsoft Entra ID and Microsoft 365. Topics include user and group provisioning, role-based access control, enterprise application SSO, MFA, Conditional Access, time-bound privileged access concepts, Teams governance, shared-link protection, and role-based licence planning.

**Skills and technologies**
- Microsoft Entra ID and Microsoft 365 administration
- User and group lifecycle design
- SSO concepts using SAML 2.0 and OpenID Connect
- MFA and Conditional Access policy design
- RBAC and least-privilege access
- Microsoft Teams governance and external collaboration controls
- Microsoft 365 licence planning

**Important scope note:** The PDF explicitly identifies sample users, domain values, policy values, and outcomes as illustrative unless independently verified in a tenant. It is presented as a hands-on implementation/lab case study and design guide, not as proof of a completed client production deployment.

[Open the IAM and Microsoft 365 case study](./wizione_online_IAM_M365_Upwork_Portfolio_COMPLETE.pdf)

### 3. Proxmox VE and Ubuntu Server infrastructure lab

**Focus:** Nested virtualisation, Linux administration, private networking, routing, and firewall troubleshooting.

The case study documents a nested lab in which Proxmox VE runs inside VirtualBox on a Windows 11 host. An Ubuntu Server 24.04 virtual machine is deployed on a private bridge. IPv4 forwarding, NAT/MASQUERADE, forwarding rules, and persistent firewall configuration restore outbound connectivity. Cockpit is enabled for browser-based server administration.

**Skills and technologies**
- Proxmox VE and Oracle VirtualBox
- Ubuntu Server 24.04 LTS
- VM deployment and nested virtualisation concepts
- Linux bridge networking and static addressing
- Routing and IPv4 forwarding
- iptables, NAT/MASQUERADE, and persistent firewall rules
- DNS and APT troubleshooting
- systemd and Cockpit

**Evidence and scope:** The PDF records successful gateway and public-IP connectivity checks, DNS resolution, and Cockpit socket status. It describes a personal hands-on lab, not a production or high-availability deployment.

[Open the Proxmox and Ubuntu lab case study](./Proxmox_Ubuntu_Lab.pdf)

## Portfolio positioning

These case studies demonstrate practical work across three complementary areas:

1. **Security operations:** detecting and responding to identity-related changes.
2. **Identity administration:** designing access controls and secure Microsoft 365 collaboration.
3. **Infrastructure operations:** deploying Linux workloads and troubleshooting virtual networks.

The documents are intended to help reviewers understand the technical problem, implementation approach, tools used, troubleshooting process, and stated scope of each project.

## Transparency

- Lab work, design proposals, and illustrative examples are labelled as such.
- No production deployment, client outcome, certification, or business result should be inferred unless explicitly supported by the relevant project evidence.
- Public copies should not contain credentials, personal recipient addresses, tenant IDs, subscription IDs, or confidential client information.
