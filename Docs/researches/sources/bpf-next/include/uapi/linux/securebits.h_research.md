# Research: sources/bpf-next/include/uapi/linux/securebits.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/securebits.h`
- Purpose: bit assignments for per-process securebits capability/exec behavior controls.
- Important symbols/config: `SECBIT_*` macros, base indices `SECURE_*`, aggregate masks `SECURE_ALL_BITS`, `SECURE_ALL_LOCKS`, `SECURE_ALL_UNPRIVILEGED`.
- Dependencies/integration: used with capability/security control syscalls/prctl paths.
- Risks: each feature consumes two bits (value + lock); userspace must set both correctly if immutability is desired.
- Study notes: notable modern additions are `SECURE_EXEC_RESTRICT_FILE` and `SECURE_EXEC_DENY_INTERACTIVE`.
