# Research: sources/bpf-next/drivers/tty/serial/sc16is7xx_spi.c

Source group: `group-003387-bb41c80e4280`
Grouped report: `Docs/researches/groups/group-003387-bb41c80e4280_research.md`

## `sources/bpf-next/drivers/tty/serial/sc16is7xx_spi.c`
- Purpose: SPI transport wrapper for the SC16IS7xx core.
- Important symbols/configuration: enforces 8-bit words and SPI mode 0, defaults `max_speed_hz` to `4 * HZ_PER_MHZ`, defines `SC16IS7XX_SPI_READ_BIT`, and builds one regmap per UART channel via `devm_regmap_init_spi()`. Read masks must include both port-select bits and the SPI read bit.
- Dependencies: SPI core, regmap-SPI backend, device match data, common SC16IS7xx exports.
- Integration role: bus-specific frontend analogous to the I2C file; it translates SPI framing quirks into regmap config and hands off to the common core.
- Risks: unsupported SPI modes fail probe early; default speed is hardcoded if firmware leaves it unset; like I2C, regmap init failures are only surfaced by the common probe path.
- Study notes: the comment about `read_flag_mask` is the main SPI-specific subtlety; everything else is transport boilerplate.
