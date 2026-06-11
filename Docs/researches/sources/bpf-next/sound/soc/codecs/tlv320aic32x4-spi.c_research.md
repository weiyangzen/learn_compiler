# Research: sources/bpf-next/sound/soc/codecs/tlv320aic32x4-spi.c

Source group: `group-004324-9d05c456af3b`
Grouped report: `Docs/researches/groups/group-004324-9d05c456af3b_research.md`

## `sources/bpf-next/sound/soc/codecs/tlv320aic32x4-spi.c`
- Purpose: SPI transport glue for the same core codec family.
- Important symbols: `aic32x4_spi_probe()`, `aic32x4_spi_remove()`, `aic32x4_spi_id`, `aic32x4_of_id`, `aic32x4_spi_driver`.
- Dependencies/integration: adjusts regmap for 7-bit register + 1 pad bit SPI framing and read flag `0x01`, then delegates to `aic32x4_probe()`.
- Risks: SPI IDs/OF table only cover `tlv320aic32x4` and `tlv320aic32x6`, unlike the I2C path which also includes TAS2505; that means variant coverage differs by bus in the visible code.
- Study notes: transport differences are limited to regmap framing and variant match tables.
