# Research: sources/bpf-next/drivers/clocksource/numachip.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/numachip.c`
- Purpose: Numachip2-specific x86 timer implementation using LCSR timer registers for a 64-bit clocksource and per-CPU one-shot clockevents.
- Important symbols: `numachip2_timer_read()`, `numachip2_set_next_event()`, `numachip_timer_interrupt()`, `numachip_timer_each()`, `numachip_timer_init()`.
- Dependencies/configuration: depends entirely on Numachip/x86 platform helpers (`numachip2_read64_lcsr`, `x86_platform_ipi_callback`, `schedule_on_each_cpu`), with no DT/OF path.
- Integration role: only activates when `numachip_system == 2`; registers a 1 GHz-equivalent (`NSEC_PER_SEC`) clocksource and sets up per-CPU deadline-style clockevents via platform IPIs.
- Risks: tight platform coupling; frequency is hard-coded through `mult=1`, `shift=0`, and `clocksource_register_hz(..., NSEC_PER_SEC)`, so correctness depends on hardware time units matching nanoseconds.
- Study notes: the event device template is copied into each per-CPU instance, then `clockevents_register_device()` is called from `schedule_on_each_cpu()` after programming local interrupt routing.
