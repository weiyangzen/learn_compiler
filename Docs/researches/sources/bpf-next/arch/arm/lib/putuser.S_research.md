# Research: sources/bpf-next/arch/arm/lib/putuser.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/putuser.S`
Low-level `__put_user_{1,2,4,8}` assembly helpers mirroring `getuser.S`, returning only an error code in `r0`. It uses `check_uaccess`, `TUSER` stores, pre-v6 byte splitting for 16-bit stores, and exception-table fixups to `__put_user_bad`; it underpins inline `put_user`.
