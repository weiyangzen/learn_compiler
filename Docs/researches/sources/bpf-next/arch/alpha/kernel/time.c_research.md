# Research: sources/bpf-next/arch/alpha/kernel/time.c

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/kernel/time.c`
- Purpose: Alpha timekeeping glue for RTC-based periodic events, QEMU paravirtual clock/alarm support, and optional RPCC clocksource registration.
- Important symbols/config: `cpu_ce` per-CPU `clock_event_device`; `rtc_timer_interrupt()` and `qemu_timer_interrupt()` drive event handlers and `irq_work`; `qemu_cs`/`clocksource_rpcc` expose clocksources; `time_init()` calibrates `est_cycle_freq` via PIT or RTC UIP transitions, validates against CPU-type bounds, and chooses the clocksource path.
- Dependencies/integration/risk: relies on Alpha HWRPB, CMOS RTC, PIT ports, `alpha_using_qemu`, `alpha_mv.init_rtc`, and `CONFIG_ALPHA_WTINT`; risks are calibration fragility on unusual firmware/hardware, RPCC restrictions in SMP/WTINT modes, and platform-specific assumptions baked into `common_init_rtc()`.
