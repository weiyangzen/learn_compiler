# Research: sources/bpf-next/arch/sh/lib/__clear_user.S

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/lib/__clear_user.S`
- Purpose: optimized user-memory zeroing with exception-table recovery.
- Important symbols: `__clear_user` clears unaligned head, aligned 32-byte body, and tail; `.Lbad_clear_user` returns uncopied byte count on fault; `__ex_table` maps each store site to the recovery label.
- Dependencies/integration: used by uaccess paths; SH4 uses `movca.l` for first cacheline store.
- Risks/study notes: return value semantics are “bytes remaining”, not errno; correctness depends on exception table entries matching every faultable store.
