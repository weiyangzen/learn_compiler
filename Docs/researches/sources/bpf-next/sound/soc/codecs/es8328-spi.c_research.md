# Research: sources/bpf-next/sound/soc/codecs/es8328-spi.c

Source group: `group-004286-fbbc88e7fc6e`
Grouped report: `Docs/researches/groups/group-004286-fbbc88e7fc6e_research.md`

## `sources/bpf-next/sound/soc/codecs/es8328-spi.c`
- Thin SPI transport wrapper for the shared ES8328 core.
- Important symbols: `es8328_spi_probe()` creates a SPI regmap and calls common `es8328_probe()`.
- Dependencies/integration: shares the same common core and regmap config as the I2C driver, but OF matching only advertises `everest,es8328`.
- Risks/study notes: no SPI-specific policy beyond regmap setup; unlike the I2C wrapper, this file does not declare an `es8388` compatible.
