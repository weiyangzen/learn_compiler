# Research: sources/bpf-next/security/selinux/include/policycap.h

Source group: `group-004200-b9ec141445a4`
Grouped report: `Docs/researches/groups/group-004200-b9ec141445a4_research.md`

## `sources/bpf-next/security/selinux/include/policycap.h`
- Purpose: enumerates SELinux policy capabilities known to this kernel build.
- Important symbols: `POLICYDB_CAP_*` enum, `__POLICYDB_CAP_MAX`, `POLICYDB_CAP_MAX`, `selinux_policycap_names`.
- Dependencies: none beyond shared headers.
- Integration role: runtime feature switches referenced heavily in `hooks.c` (`netpeer`, `openperm`, `extsockclass`, `memfd_class`, `bpf_token_perms`, etc.).
- Risks: enum ordering must match the names array and policy storage layout.
- Study notes: many seemingly hardcoded behavior branches in `hooks.c` are actually policycap-gated; keep this list nearby when reading those paths.
