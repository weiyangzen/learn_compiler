# Research: sources/bpf-next/drivers/clocksource/timer-tegra.c

Source group: `group-001199-9c5811301b9e`
Grouped report: `Docs/researches/groups/group-001199-9c5811301b9e_research.md`

## `sources/bpf-next/drivers/clocksource/timer-tegra.c`
- Purpose: early-init Tegra timer driver providing per-CPU clockevents, a 1 MHz clocksource/sched_clock, and a suspend-nonstop RTC-backed clocksource on Tegra20-class parts.
- Important symbols: `tegra_to` is the per-CPU `timer_of` template; `tegra_init_timer()` does DT init, microsecond-divider programming, IRQ setup, clocksource registration, and CPU hotplug registration; `suspend_rtc_clocksource` exposes RTC milliseconds via `tegra_rtc_read_ms()`.
- Hardware/config assumptions: the `usec_config` switch hardcodes accepted parent clock rates and programs `TIMERUS_USEC_CFG` to derive 1 MHz; Tegra20 maps CPUs to `TIMER1..4`, later SoCs use `TIMER10+`.
- Dependencies: Linux `timer-of` helpers, DT IRQ/address parsing, `clockevents_config_and_register()`, `clocksource_mmio_init()`, `sched_clock_register()`, and CPU hotplug state `CPUHP_AP_TEGRA_TIMER_STARTING`.
- Integration role: registered through `TIMER_OF_DECLARE()` for `"nvidia,tegra210-timer"`, `"nvidia,tegra20-timer"`, and `"nvidia,tegra20-rtc"`; intended to outrank ARM TWD/arch timers on affected SoCs.
- Risks: unsupported parent frequencies fail probe with `-EINVAL`; the RTC path explicitly warns about races with the separate `tegra_rtc` driver on RTC shadow registers; cleanup relies on freeing any per-CPU IRQ mappings after partial init failure.
- Study notes: the timer uses an `n+1` countdown encoding, so `set_next_event()` writes `cycles - 1`; min/max clockevent limits are chosen to match that hardware quirk.
