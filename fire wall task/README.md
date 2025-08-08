# Firewall Configuration and Testing – Windows

## Objective
To configure Windows Defender Firewall rules to block and allow specific network traffic, verify the rules, and understand how firewalls filter connections.

---

## Tools Used
- Windows 11
- Windows Defender Firewall with Advanced Security

---

## Steps Performed

### 1. Access Windows Defender Firewall
- Opened **Windows Defender Firewall** from the Start menu.
- Navigated to **Advanced Settings** to view inbound and outbound rules.
- *Screenshot: firewall-main.png*

---

### 2. View Current Rules
- Checked **Inbound Rules** to understand existing firewall configurations.
- *Screenshot: inbound-rules.png*

---

### 3. Create a Rule to Block Telnet (Port 23)
1. Clicked **New Rule** in Inbound Rules.
2. Selected **Port** → **TCP** → entered port `23`.
3. Selected **Block the connection**.
4. Applied the rule to **Domain**, **Private**, and **Public** profiles.
5. Named the rule `Block Telnet Port 23`.
- *Screenshot: block-telnet-rule.png*

---

### 4. (Optional) Create a Rule to Allow SSH (Port 22)
1. Created another inbound rule for **TCP port 22**.
2. Selected **Allow the connection**.
3. Applied it to all profiles.
4. Named it `Allow SSH Port 22`.
- *Screenshot: allow-ssh-rule.png*

---

### 5. Testing the Rule
- Attempted to connect to the blocked port (Port 23) — connection failed.
- Verified in Nessus/PowerShell that the port was not accessible.
- *Screenshot: test-result.png*

---

### 6. Removing the Rule
- Located the `Block Telnet Port 23` rule in Inbound Rules.
- Right-clicked and selected **Delete**.
- *Screenshot: delete-rule.png*

---

## Conclusion
By creating and testing firewall rules, we confirmed that:
- Windows Defender Firewall can successfully block specific ports.
- Proper firewall configuration is essential for preventing unauthorized access.
- Rules can be created, tested, and removed without affecting other network services.

---

**Task Completed ✅**
