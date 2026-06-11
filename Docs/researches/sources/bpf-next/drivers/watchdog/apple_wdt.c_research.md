# Research: sources/bpf-next/drivers/watchdog/apple_wdt.c

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/watchdog/apple_wdt.c`
- Purpose: Apple SoC watchdog driver using WD1 of a multi-watchdog MMIO block, with restart support.
- Important symbols/config: MMIO layout for WD0/WD1/WD2, control bits `APPLE_WDT_CTRL_*`, and `APPLE_WDT_TIMEOUT_DEFAULT`. `struct apple_wdt` holds register base and reference clock rate.
- Hardware behavior: start/ping both zero `WD1_CUR_TIME`; timeout is enforced by programming `WD1_BITE_TIME = clk_rate * seconds`. Restart writes bite time `0`, enables reset, flushes, and busy-waits 150 ms for SoC reset.
- Dependencies/integration: DT-compatible `"apple,wdt"`, enabled clock via `devm_clk_get_enabled`, watchdog core registration, PM suspend/resume, and restart priority 128.
- Risks: `set_timeout` caps the programmed hardware bite time to `max_hw_heartbeat_ms`, but leaves `wdd->timeout` at the requested value; framework-assisted pings are therefore required for oversized requested timeouts. Only WD1 is used even though the comments describe richer WD0 capabilities.
- Study notes: boot-time detection of already-running hardware is done by checking `APPLE_WDT_CTRL_RESET_EN` and setting `WDOG_HW_RUNNING`.
