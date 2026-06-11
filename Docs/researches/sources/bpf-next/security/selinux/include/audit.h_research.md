# Research: sources/bpf-next/security/selinux/include/audit.h

Source group: `group-004200-b9ec141445a4`
Grouped report: `Docs/researches/groups/group-004200-b9ec141445a4_research.md`

## `sources/bpf-next/security/selinux/include/audit.h`
- Purpose: public SELinux-internal interface for audit-rule support tied to LSM audit hooks.
- Important symbols: `selinux_audit_rule_avc_callback()`, `selinux_audit_rule_init()`, `selinux_audit_rule_free()`, `selinux_audit_rule_match()`, `selinux_audit_rule_known()`.
- Dependencies: kernel audit types (`audit.h`) and LSM property representation.
- Integration role: declarations consumed by hook registration in `hooks.c` and by SELinux audit rule implementation elsewhere.
- Risks: interface is narrow but rule lifecycle is manual; callers must pair init/free correctly.
- Study notes: useful when tracing how SELinux-specific audit fields are attached to generic audit rules.
