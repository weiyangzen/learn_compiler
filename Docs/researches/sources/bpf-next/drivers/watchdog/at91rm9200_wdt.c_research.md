# Research: sources/bpf-next/drivers/watchdog/at91rm9200_wdt.c

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/watchdog/at91rm9200_wdt.c`
- Purpose: older AT91RM9200 watchdog driver using the system timer (`ST`) regmap and legacy miscdevice API.
- Important symbols/config: module param `wdt_time`, optional `nowayout`, restart handler `at91rm9200_restart_nb`, and global `regmap_st` for AT91 ST registers.
- Hardware behavior: start/stop/reload manipulate `AT91_ST_WDMR`/`AT91_ST_CR`; timeout calculation is based on the 256 Hz effective watchdog clock. Restart is implemented by programming reset enable and forcing a watchdog reset event.
- Dependencies/integration: obtains regmap from parent syscon node, registers `/dev/watchdog` miscdevice, and adds a restart handler. Suspend/shutdown stop the watchdog; resume restarts it only if the device was open.
- Risks: global singleton state (`regmap_st`, `at91wdt_miscdev.parent`, busy bit) means only one instance is supported. This is not a framework `watchdog_device`, so it bypasses newer watchdog-core behavior. Stop capability depends on `nowayout`.
- Study notes: contrast with `at91sam9_wdt.c`, which uses the watchdog framework and a timer-assisted keepalive model instead of this simpler open/close-triggered lifecycle.
