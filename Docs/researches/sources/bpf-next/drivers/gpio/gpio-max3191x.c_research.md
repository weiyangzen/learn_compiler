# Research: sources/bpf-next/drivers/gpio/gpio-max3191x.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-max3191x.c`
- Purpose: SPI GPIO input driver for daisy-chained MAX3191x 24V digital input serializers, with optional status-byte diagnostics and debounce pin control.
- Important symbols/configuration: supports 8-bit mode and 16-bit mode (`STATUS_BYTE_DISABLED/ENABLED`); `max3191x_readout_locked()` reads the whole chain, checks CRC8, overtemperature, and undervoltage, and optionally samples external fault GPIOs; debounce is configured through optional `maxim,db0`/`maxim,db1` GPIOs based on requested debounce ranges.
- Dependencies/integration: SPI driver with OF and SPI ID tables; requires one SPI transfer spanning the entire daisy chain; optional GPIO arrays configure `modesel`, `fault`, and debounce pins.
- Risks/study notes: any fault on a chip causes reads from that chip to return `-EIO` while allowing other chips to work; fault-pin handling assumes either a single shared pin or one per chip; probe silently ignores malformed optional GPIO arrays by returning `NULL` from helper paths.
