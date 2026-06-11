# Research: sources/bpf-next/sound/soc/codecs/pcm3060-spi.c

Source group: `group-004301-01e9aa7af716`
Grouped report: `Docs/researches/groups/group-004301-01e9aa7af716_research.md`

## `sources/bpf-next/sound/soc/codecs/pcm3060-spi.c`
- SPI transport wrapper for PCM3060, parallel to the I2C file. It allocates private state, stores it with `spi_set_drvdata()`, initializes SPI regmap access, and defers to `pcm3060_probe()`.
- Important symbols: `pcm3060_spi_probe()`, `pcm3060_spi_id`, `pcm3060_of_match`, `pcm3060_spi_driver`. Dependencies are SPI core, regmap SPI helpers, and the shared codec core.
- Study note: transport symmetry with the I2C wrapper means the functional behavior should be identical above the regmap layer.
