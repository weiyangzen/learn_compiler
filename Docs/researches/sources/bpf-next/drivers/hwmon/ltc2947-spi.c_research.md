# Research: sources/bpf-next/drivers/hwmon/ltc2947-spi.c

Source group: `group-001889-ad9c1a6787cd`
Grouped report: `Docs/researches/groups/group-001889-ad9c1a6787cd_research.md`

## `sources/bpf-next/drivers/hwmon/ltc2947-spi.c`
- Purpose: SPI transport wrapper for the LTC2947 core.
- Important symbols: `ltc2947_regmap_config` uses 16-bit register words, 8-bit values, and `read_flag_mask = BIT(0)`; `ltc2947_probe()` initializes SPI regmap and delegates to `ltc2947_core_probe()`.
- Dependencies: SPI/regmap plus shared `ltc2947.h`.
- Integration role: bus-specific probe/ID plumbing while reusing all hwmon logic from the core.
- Risks: SPI register framing differs from I2C; any device-specific SPI protocol mismatch would surface here, not in the core.
- Study notes: the main thing to understand is the regmap configuration difference versus I2C.
