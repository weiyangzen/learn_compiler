# Research: sources/bpf-next/drivers/rtc/rtc-rs5c348.c

Source group: `group-003147-7365bf9c4ab5`
Grouped report: `Docs/researches/groups/group-003147-7365bf9c4ab5_research.md`

## `sources/bpf-next/drivers/rtc/rtc-rs5c348.c`
- Purpose: SPI RTC driver for Ricoh `RS5C348`, supporting time read/write with 12h/24h interpretation based on chip configuration.
- Important symbols/config: `RS5C348_CMD_*` encodes single/burst SPI commands; `RS5C348_BIT_24H`, `RS5C348_BIT_XSTP`, and `RS5C348_BIT_VDET` drive mode and validity checks; `struct rs5c348_plat_data` stores whether hardware is in 24-hour mode.
- Dependencies: SPI core, RTC core, BCD helpers. The header comment states the board must configure SPI as mode 1 with active-high chip select.
- Integration role: `probe()` sanity-checks the part, reads `CTL1` to determine 12h/24h mode, allocates the RTC, and registers only time ops.
- Risks: transport assumptions are board-critical; if SPI mode or CS polarity is wrong, the driver has no fallback. No alarm support is implemented even though control registers are visible.
- Study notes: both read and write intentionally prepend extra SPI traffic before the seconds register to span the carry window and avoid inconsistent snapshots.
