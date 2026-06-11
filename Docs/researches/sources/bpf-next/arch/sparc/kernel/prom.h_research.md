# Research: sources/bpf-next/arch/sparc/kernel/prom.h

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/prom.h`
- Purpose: tiny shared header for PROM/device-tree support.
- Important symbols: `of_console_init()`, `prom_early_allocated`.
- Dependencies/integration: included by PROM construction and IRQ translation code.
- Risks/study notes: no policy here; it is purely a declaration point for common PROM state.
