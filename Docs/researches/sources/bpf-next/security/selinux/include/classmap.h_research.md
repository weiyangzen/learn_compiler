# Research: sources/bpf-next/security/selinux/include/classmap.h

Source group: `group-004200-b9ec141445a4`
Grouped report: `Docs/researches/groups/group-004200-b9ec141445a4_research.md`

## `sources/bpf-next/security/selinux/include/classmap.h`
- Purpose: defines the string mapping from SELinux object classes and permissions to their policy names.
- Important symbols: `COMMON_*_PERMS` macros and the global `secclass_map[]` array.
- Dependencies: capability and socket-family kernel enums; compile-time guards on `CAP_LAST_CAP` and `PF_MAX`.
- Integration role: canonical name table for policy parsing, diagnostics, unknown-message logging, and any class/perm stringification.
- Risks: tightly coupled to kernel enum growth and SELinux policy class definitions; the `#error` guards intentionally force updates when capabilities or address families expand.
- Study notes: new SELinux permissions/classes usually require synchronized updates here, in policy definitions, and often in switch statements inside `hooks.c`.
