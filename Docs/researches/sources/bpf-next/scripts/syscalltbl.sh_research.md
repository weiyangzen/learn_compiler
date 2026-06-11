# Research: sources/bpf-next/scripts/syscalltbl.sh

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/scripts/syscalltbl.sh`
- Purpose: emits syscall dispatch macro invocations (`__SYSCALL`, `__SYSCALL_WITH_COMPAT`, etc.) from a syscall table, filling gaps with `sys_ni_syscall`.
- Important symbols/configuration: validates numeric ordering with `nxt`; recognizes compat `-` suppression and optional `noreturn` column; generates dense ranges by padding missing numbers.
- Dependencies/integration: downstream consumers provide definitions of `__SYSCALL*` macros. This is part of arch syscall table generation from `syscall.tbl`.
- Risks/study notes: duplicates or out-of-order numbers are fatal. Because it synthesizes gaps automatically, a missing intended row silently becomes `sys_ni_syscall`.
