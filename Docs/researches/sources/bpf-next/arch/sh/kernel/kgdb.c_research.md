# Research: sources/bpf-next/arch/sh/kernel/kgdb.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/kgdb.c`
- Purpose: SH KGDB backend: register descriptions, breakpoint instruction bytes, single-step emulation by patching the next instruction with `STEP_OPCODE`, and die-notifier integration.
- Integration: handles trap-based debug entry and exposes register get/set helpers expected by generic KGDB. Risk/study: single-step for branch/delay-slot instructions is approximate by design, and `stepped_address/stepped_opcode` are global state, so review assumptions about single-CPU debugger execution.
