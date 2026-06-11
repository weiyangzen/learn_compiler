# Research: sources/bpf-next/arch/hexagon/kernel/time.c

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/time.c`
Purpose: clocksource/clockevent setup, delay loops, and SMP timer broadcast. Key items: VM cycle counter as clocksource, mapped RTOS timer device as oneshot clockevent, per-CPU dummy clockevents for SMP broadcast/IPI handling, deferred `time_init_deferred()` after `ioremap`, and busy-wait `__delay/__udelay` via `__vmgettime()`. Dependencies/integration: setup code seeds frequency globals; SMP code invokes `ipi_timer()`. Risks/study: timer resources are hard-coded; `fudgefactor` in `__udelay()` is heuristic simulator tuning.
