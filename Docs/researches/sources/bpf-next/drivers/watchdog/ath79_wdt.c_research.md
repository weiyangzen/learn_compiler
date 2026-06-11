# Research: sources/bpf-next/drivers/watchdog/ath79_wdt.c

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/watchdog/ath79_wdt.c`
- Purpose: Atheros AR71xx/AR724x/AR913x watchdog driver with legacy miscdevice interface over a simple MMIO watchdog.
- Important symbols/config: `WDOG_REG_CTRL`, `WDOG_REG_TIMER`, action bits including `WDOG_CTRL_ACTION_FCR`, module params `timeout` and `nowayout`, and boot-status extraction from `WDOG_CTRL_LAST_RESET`.
- Hardware behavior: `keepalive` writes `wdt_freq * timeout` to the timer register; `enable` writes the timeout, delays 2 µs so hardware latches it, then selects full-chip-reset action. `disable` sets action to none.
- Dependencies/integration: DT-compatible `"qca,ar7130-wdt"`, clock `"wdt"`, miscdevice `/dev/watchdog`, and raw open/write/ioctl flow instead of watchdog core registration.
- Risks: timeout max depends on clock rate and 32-bit register capacity. The 2 µs delay before enabling is hardware-mandated and easy to overlook. Because it is a legacy driver, it does not benefit from framework-managed boot-running semantics.
- Study notes: boot status is carried as `WDIOF_CARDRESET` if the last-reset bit is set in control register at probe.
