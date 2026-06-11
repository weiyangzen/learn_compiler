# Research: sources/bpf-next/drivers/platform/x86/portwell-ec.c

Source group: `group-003091-bcec58ed085f`
Grouped report: `Docs/researches/groups/group-003091-bcec58ed085f_research.md`

## `sources/bpf-next/drivers/platform/x86/portwell-ec.c`
- Purpose: Portwell EC driver for certain ITE-based boards, exposing GPIO, hwmon temperature/voltage sensors, and a watchdog over a fixed I/O range.
- Important symbols/configuration: fixed EC I/O window `0xe300`; `pwec_master_data` describes all possible sensors; `pwec_board_info_*` masks board-visible channels; `pwec_gpio_chip`, `pwec_chip_info`, and `ec_wdt_dev` register the three subsystem frontends.
- Dependencies/integration: uses DMI to choose sensor masks unless `force=1`; requests the I/O region, verifies firmware vendor string `"PWG"`, then registers with GPIO, hwmon, and watchdog subsystems from one platform device.
- Risks: watchdog device is global/static rather than per-instance; GPIO direction changes are intentionally disabled because they are unsafe on some boards; forcing load bypasses DMI safety and assumes the default full sensor map; suspend/resume only toggles watchdog if it is active.
- Study notes: `pwec_read16_stable()` and `pwec_wdt_get_timeleft()` are small but important anti-rollover patterns worth reusing when reading split EC counters.
