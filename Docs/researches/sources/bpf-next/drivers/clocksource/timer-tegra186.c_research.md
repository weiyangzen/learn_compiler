# Research: sources/bpf-next/drivers/clocksource/timer-tegra186.c

Source group: `group-001199-9c5811301b9e`
Grouped report: `Docs/researches/groups/group-001199-9c5811301b9e_research.md`

## `sources/bpf-next/drivers/clocksource/timer-tegra186.c`
- Purpose: platform driver for Tegra186/Tegra234 timer blocks exposing three clocksources (`tsc`, `osc`, `usec`) and one watchdog built on a preconfigured timer.
- Important symbols: `struct tegra186_timer` owns MMIO base and registered clocksources; `tegra186_wdt_create()` reconstructs watchdog state from `WDTCR`; `tegra186_timer_tsc_read()` does an atomic-ish 56-bit read by rereading high bits.
- SoC configuration: `tegra186_timer_soc` only carries `num_timers`/`num_wdts`; match table selects between Tegra186 and Tegra234 layouts for watchdog register offsets.
- Dependencies: platform bus, OF match data, Linux clocksource and watchdog subsystems, PM ops for watchdog re-enable on resume.
- Integration role: registered as `module_platform_driver(tegra186_wdt_driver)` for `"nvidia,tegra186-timer"` and `"nvidia,tegra234-timer"`.
- Risks: `platform_get_irq(pdev, 0)` is called but its value is discarded; `struct tegra186_tmr.hwirq` is initialized to `0` and never updated in this file, so `tegra186_wdt_enable()` always unmasks `TKEIE(...0)`; `num_wdts` is stored but unused in the visible code.
- Study notes: watchdog timeout semantics are non-obvious: the timer is programmed to one-fifth of the requested timeout and reset occurs on the fifth expiration, which explains the `get_timeleft()` reconstruction logic.
