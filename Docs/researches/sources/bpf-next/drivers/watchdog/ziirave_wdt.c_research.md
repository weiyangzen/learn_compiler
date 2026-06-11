# Research: sources/bpf-next/drivers/watchdog/ziirave_wdt.c

Source group: `group-003518-17d3293f636f`
Grouped report: `Docs/researches/groups/group-003518-17d3293f636f_research.md`

## `sources/bpf-next/drivers/watchdog/ziirave_wdt.c`
- Purpose: I2C watchdog driver for Zodiac RAVE hardware plus sysfs-driven firmware update/inspection support.
- Important symbols/config: watchdog register commands (`ZIIRAVE_WDT_*`), firmware-update protocol (`ZIIRAVE_CMD_*`), `struct ziirave_wdt_data`, sysfs attrs `firmware_version`, `bootloader_version`, `reset_reason`, `update_firmware`, module params `wdt_timeout`, `reset_duration`, `nowayout`.
- Dependencies/integration: I2C SMBus byte/block ops, ihex firmware loader/parsing, watchdog core registration, OF property `reset-duration-ms`.
- Risks: firmware update is synchronous and stateful, with sleeps and bootloader jumps; readonly address filtering and page-boundary split logic are critical for correctness; reset reason is validated against a sparse string table and invalid values fail probe.
- Study notes: this is both a watchdog driver and a field-update transport. Read `ziirave_firm_upload()` and `ziirave_firm_verify()` together; sysfs update path re-reads firmware revision and reapplies timeout after flashing.
