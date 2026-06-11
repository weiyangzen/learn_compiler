# Research: sources/bpf-next/sound/soc/codecs/tlv320aic23-spi.c

Source group: `group-004323-7ce940f9dab6`
Grouped report: `Docs/researches/groups/group-004323-7ce940f9dab6_research.md`

## `sources/bpf-next/sound/soc/codecs/tlv320aic23-spi.c`
- Purpose: thin SPI transport wrapper for the shared `tlv320aic23` core.
- Important symbols/config: `aic23_spi_probe()` forces `SPI_MODE_0`, runs `spi_setup()`, creates a SPI regmap using `tlv320aic23_regmap`, then calls common probe.
- Dependencies/integration: depends on `tlv320aic23.h` and `tlv320aic23.c`; exposes only a `spi_driver`.
- Risks/study notes: no device-id/OF match table is provided here, so matching relies on board setup and driver naming; all codec behavior lives in the common core.
