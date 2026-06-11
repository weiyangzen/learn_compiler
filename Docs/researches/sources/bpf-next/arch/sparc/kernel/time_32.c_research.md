# Research: sources/bpf-next/arch/sparc/kernel/time_32.c

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/time_32.c`
- Purpose: 32-bit SPARC clocksource/clockevent and RTC bring-up for SBUS/PCI-era machines.
- Important symbols: `timer_interrupt()`, global `timer_ce` / per-CPU `sparc32_clockevent`, `timer_cs`, `register_percpu_ce()`, `clock_probe()`, `time_init()`, `sparc32_late_time_init()`.
- Dependencies: `sparc_config` callbacks/feature flags, SBUS timer registers, platform RTC registration (`m48t59`), and generic clocksource/clockevent infrastructure.
- Integration role: chooses PCI vs SBUS timer init, exposes a periodic global timer clockevent and optional per-CPU profile timers, and registers RTC backing devices from OF.
- Risks/study: `timer_cs` relies on `timer_cs_internal_counter` plus hardware offset under a seqlock; SMP behavior depends on backend-populated `sparc_config.features` such as `FEAT_L14_ONESHOT`.
