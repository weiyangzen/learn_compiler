# Research: sources/bpf-next/drivers/watchdog/armada_37xx_wdt.c

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/watchdog/armada_37xx_wdt.c`
- Purpose: Marvell Armada 37xx watchdog driver using one hardware counter as the watchdog and another as a retrigger source.
- Important symbols/config: counter control/count register macros, `CNTR_ID_RETRIGGER` = 0 and `CNTR_ID_WDOG` = 1, `WDT_TIMER_SELECT` in a syscon block. Module params `timeout` and `nowayout`.
- Hardware design: counter 1 is the active watchdog; counter 0 is configured so an end-count event retriggers counter 1. `ping` works by disable/enable of counter 0, avoiding disable/re-enable of the true watchdog.
- Dependencies/integration: platform MMIO resource plus a syscon regmap referenced by phandle `"marvell,system-controller"`, enabled clock, watchdog core registration, and system sleep PM ops.
- Risks: the dual-counter scheme is subtle and hardware-specific; mistakes in counter mode/prescaler programming would silently break keepalive behavior. `max_timeout` is exposed as `UINT_MAX` seconds because counters are 64-bit, so userspace-visible range is huge and tied to clock math.
- Study notes: `armada_37xx_wdt_is_running` checks both timer selection and `CNTR_CTRL_ACTIVE`, which is how probe preserves bootloader-started watchdog state.
