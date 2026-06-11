# Research: sources/bpf-next/include/dt-bindings/clock/ingenic,sysost.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/ingenic,sysost.h`
This header defines OST timer clock indices for per-CPU/global timers and event timers, including legacy aliases where `OST_CLK_PERCPU_TIMER` equals timer0 and `OST_CLK_EVENT_TIMER` equals event timer1. Integration risk is alias confusion: several names intentionally share values, so driver behavior depends on which timer bank a consumer is addressing.
