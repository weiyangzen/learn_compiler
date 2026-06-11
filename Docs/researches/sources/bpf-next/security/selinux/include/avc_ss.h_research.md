# Research: sources/bpf-next/security/selinux/include/avc_ss.h

Source group: `group-004200-b9ec141445a4`
Grouped report: `Docs/researches/groups/group-004200-b9ec141445a4_research.md`

## `sources/bpf-next/security/selinux/include/avc_ss.h`
- Purpose: AVC-facing declarations for security-server reset and class/permission name mapping.
- Important symbols: `avc_ss_reset()`, `struct security_class_mapping`, `secclass_map[]`.
- Dependencies: basic types only; actual mapping data is supplied by `classmap.h`.
- Integration role: bridges policy/security-server concepts to the AVC and warning/audit paths; `hooks.c` uses `secclass_map` for netlink warning output.
- Risks: class map ordering must stay consistent with SELinux class numbering.
- Study notes: read together with `classmap.h`; this file is the declaration side.
