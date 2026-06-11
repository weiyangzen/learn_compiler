# Research: sources/bpf-next/arch/arm/lib/getuser.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/getuser.S`
Defines the low-level `__get_user_{1,2,4,8}` assembly entry points plus some big-endian special forms, returning error in `r0` and data in `r2/r3`. It uses `check_uaccess`, `TUSER` access macros, exception-table fixups to `__get_user_bad{,8}`, and architecture-specific byte assembly on pre-v6. Integration is the core asm uaccess read ABI used by inline `get_user` expansions.
