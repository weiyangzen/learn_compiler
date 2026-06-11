# Research: sources/bpf-next/include/asm-generic/resource.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/resource.h`
- Purpose: generic initial `rlimit` table for the init task.
- Key symbols: `INIT_RLIMITS` macro populating all `RLIMIT_*` slots.
- Dependencies/integration: depends on UAPI resource constants and other limit macros like `_STK_LIM`, `INR_OPEN_CUR`, `MLOCK_LIMIT`.
- Risks/study notes: boot-time defaults here shape process limits globally until changed; values are policy, not mechanism.
