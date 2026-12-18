# Just-In-Time (JIT) Privileged Access Governance in Microsoft Entra ID

## 1. Executive Summary & Risk Context
In **VeloTech's** baseline environment, administrative accounts held standing (`Active`) directory roles. Standing privileges create an unlimited window of exposure for attackers and increase the blast radius of any compromised admin credential.

This project implements a **Zero Standing Privilege (ZSP)** architecture using **Microsoft Entra Privileged Identity Management (PIM)**, replacing permanent role assignments with time-bound, audited **Just-In-Time (JIT)** activations integrated with phishing-resistant MFA.

---

## 2. Architecture & PIM Decision Patterns

```mermaid
flowchart TD
    subgraph Identities["Identity & Governance Plane"]
        BG["Break Glass Admin 01<br/>(Permanent Active - Emergency Exception)"]
        ADM["Ion Admin<br/>(Eligible Engineer)"]
        APP["Global Admin Approver<br/>(Peer / Manager Approval)"]
    end

    subgraph PIM["Privileged Identity Management (JIT Controls)"]
        ROLE["Entra Role: Authentication Administrator<br/>(Max 2h | Phishing-Resistant MFA + Justification + Ticket)"]
        GRP["PIM for Groups: SG-VT-PIM-SecurityAdmins<br/>(Mapped to Security Administrator | Max 4h + Approval)"]
    end

    subgraph Workloads["AI & Workload Identity Boundary"]
        WI["Managed Identities / Service Principals<br/>(Governed by Least-Privilege Azure RBAC — Not PIM)"]
    end

    BG -->|"Always-On Emergency Access"| ROLE
    ADM -->|"Self-Service JIT Activation"| ROLE
    ADM -->|"Requests Group Elevation"| GRP
    APP -->|"Approves Request"| GRP
```

### Key Architectural Design Patterns Applied
1. **Eligible by Default (Zero Standing Privileges):** Converted permanent admin assignments into time-bound `Eligible` assignments with strict maximum activation windows (2–4 hours).
2. **Scoped Blast-Radius Controls:** Applied stronger controls (peer approval workflow) to higher-impact roles (`Security Administrator` via PIM for Groups) while allowing self-service JIT activation with ticket tracking for operational roles (`Authentication Administrator`).
3. **PIM for Groups (Configuration Drift Prevention):** Replaced per-user role assignments with a role-assignable security group (`SG-VT-PIM-SecurityAdmins`) so team-wide activation policies are managed in one place.
4. **Break-Glass Emergency Exception:** Excluded `Break Glass Admin 01` from PIM activation dependencies, keeping it permanently `Active` and isolated to guarantee tenant recovery during identity provider outages.
5. **Human vs. Workload Identity Separation:** Established an architectural boundary between human engineers (governed by time-bound PIM activations) and non-human AI/application workloads (governed by Azure RBAC and Managed Identities without interactive elevation).

---

## 3. Implementation & Verification

### Phase 1: Eliminating Standing Privileges on Entra Directory Roles
* Configured **Authentication Administrator** role settings in PIM: **2-hour maximum duration**, **Phishing-resistant MFA** (enforced via Conditional Access policy `CA01`), mandatory **business justification**, and **ITSM ticket number**.
* Migrated `Ion Admin` from `Active` (permanent) to `Eligible` assignment.

![PIM Eligible Entra Role](screenshots/01-pim-entra-role-eligible.png)

### Phase 2: Scaling Governance with PIM for Groups & Approval Workflows
* Provisioned a role-assignable security group (`SG-VT-PIM-SecurityAdmins`) bound to the **Security Administrator** directory role.
* Onboarded the group into **PIM for Groups** with a **4-hour activation limit**, mandatory justification, and **peer approval** required from a Global Administrator.
* Assigned `Ion Admin` as an `Eligible` member of the group.

![PIM Group Eligible Assignment](screenshots/02-pim-group-eligible-assignment.png)

### Phase 3: End-to-End JIT Elevation, Approval & Audit Telemetry
* Tested the live elevation workflow from `Ion Admin's` perspective:
  * Activated `Authentication Administrator` with ticket reference `INC-2026-104` after completing FIDO2/Passkey MFA verification.
  * Submitted a JIT activation request for `SG-VT-PIM-SecurityAdmins` and verified the pending approval queue and peer approval workflow.
* Validated full traceability of all elevations, justifications, and expiration timers in **PIM Audit History**.

![PIM Approval Workflow](screenshots/03-pim-approval-workflow.png)
![PIM Audit History](screenshots/04-pim-audit-history.png)

---

## 4. Security & Compliance Outcomes
* **Eliminated Standing Admin Exposure:** Zero day-to-day administrators hold permanent active privileges.
* **Complete Audit Trail:** Every administrative action is tied to a verified phishing-resistant session, a business justification, and an approved time window.
* **Reduced Configuration Drift:** Group-based PIM governance ensures consistent security policies across administrative teams.
