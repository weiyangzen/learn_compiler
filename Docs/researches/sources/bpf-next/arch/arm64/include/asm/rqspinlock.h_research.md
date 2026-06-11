# Research: sources/bpf-next/arch/arm64/include/asm/rqspinlock.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/rqspinlock.h`
Purpose: arm64 override for `res_smp_cond_load_acquire()` used by rqspinlock slow paths. It supplies timeout-aware polling helpers that avoid indefinite WFE sleep when event-stream wakeups are unavailable, then includes generic rqspinlock code. Risk: two distinct behaviors exist depending on `arch_timer_evtstrm_available()`, so latency/fairness analysis must include both paths.
