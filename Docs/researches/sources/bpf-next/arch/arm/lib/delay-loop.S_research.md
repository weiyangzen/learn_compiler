# Research: sources/bpf-next/arch/arm/lib/delay-loop.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/delay-loop.S`
Provides loop-based delay routines `__loop_udelay`, `__loop_const_udelay`, and `__loop_delay`, using `loops_per_jiffy` and `UDELAY_MULT`. Integration is the baseline delay backend before or instead of timer-based registration; risks are the usual calibration sensitivity and busy-wait semantics.
