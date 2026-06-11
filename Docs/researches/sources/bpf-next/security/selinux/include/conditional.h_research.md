# Research: sources/bpf-next/security/selinux/include/conditional.h

Source group: `group-004200-b9ec141445a4`
Grouped report: `Docs/researches/groups/group-004200-b9ec141445a4_research.md`

## `sources/bpf-next/security/selinux/include/conditional.h`
- Purpose: declarations for SELinux boolean/policy conditional management, mainly exported to selinuxfs-facing code.
- Important symbols: `security_get_bools()`, `security_set_bools()`, `security_get_bool_value()`.
- Dependencies: `security.h` and `struct selinux_policy`.
- Integration role: lightweight API surface for runtime boolean inspection and updates.
- Risks: none visible here beyond coupling to policy internals.
- Study notes: this header is purely declarative in this subset; behavior lives elsewhere.
