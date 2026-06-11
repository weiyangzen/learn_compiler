# Research: sources/bpf-next/drivers/gpio/gpio-mc33880.c

Source group: `group-001311-42bd275c6693`
Grouped report: `Docs/researches/groups/group-001311-42bd275c6693_research.md`

## `sources/bpf-next/drivers/gpio/gpio-mc33880.c`
- Purpose: SPI GPIO driver for the MC33880 high-side/low-side switch, effectively exposing 8 output-only GPIOs backed by one cached output byte.
- Important symbols/configuration: `struct mc33880`, `port_config` shadow byte, `mc33880_write_config()`, `__mc33880_set()`, `mc33880_set()`.
- Dependencies/integration: SPI driver; requires `struct mc33880_platform_data` with a nonzero `base`; uses `spi_setup()` with `bits_per_word = 8`.
- Risks/study notes: no input support, no direction switching to input, no IRQ support; probe writes the configuration twice by design; comments/macros about pin config appear inherited boilerplate and are unused here.
