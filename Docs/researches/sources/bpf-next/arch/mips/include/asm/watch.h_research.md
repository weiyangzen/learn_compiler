# Research: sources/bpf-next/arch/mips/include/asm/watch.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/watch.h`
- Watchpoint register management API and lazy-restore hook used on context switch.
- Important symbols: install/read/clear/probe functions and `__restore_watch(task)` gated by `CONFIG_HARDWARE_WATCHPOINTS` plus `TIF_LOAD_WATCH`.
- Study note: the lazy restore ties debug state directly into thread flags and `switch_to()`.
