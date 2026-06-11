# Research: sources/bpf-next/arch/um/kernel/ksyms.c

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/kernel/ksyms.c`
- Purpose: exports selected UML host-wrapper symbols to modules/other code.
- Important symbols: `EXPORT_SYMBOL` lines for signal state, file/socket helpers, helper processes, SIGIO, and `syscall`.
- Dependencies/integration: module symbol namespace for UML-specific facilities.
- Risks/study notes: the exported surface matches the host-OS abstraction layer more than a normal hardware arch.
