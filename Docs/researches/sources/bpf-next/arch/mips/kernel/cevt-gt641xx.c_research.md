# Research: sources/bpf-next/arch/mips/kernel/cevt-gt641xx.c

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/kernel/cevt-gt641xx.c`
- Purpose: GT641xx timer0 clockevent support.
- Important symbols: base clock setter/state checker, timer0 shutdown/oneshot/periodic handlers, `gt641xx_timer0_clockevent`, init via `arch_initcall`.
- Dependencies/integration: uses raw GT register macros and a raw spinlock around timer control register updates.
- Risks/study notes: initialization silently does nothing if `gt641xx_base_clock` was never set; correctness depends on external platform code calling the setter first.
