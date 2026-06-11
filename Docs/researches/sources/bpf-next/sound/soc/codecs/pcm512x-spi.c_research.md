# Research: sources/bpf-next/sound/soc/codecs/pcm512x-spi.c

Source group: `group-004301-01e9aa7af716`
Grouped report: `Docs/researches/groups/group-004301-01e9aa7af716_research.md`

## `sources/bpf-next/sound/soc/codecs/pcm512x-spi.c`
- SPI transport companion for PCM512x. It initializes the shared SPI regmap and forwards to `pcm512x_probe()`/`pcm512x_remove()`.
- Important symbols: `pcm512x_spi_probe()`, `pcm512x_spi_remove()`, SPI/OF match tables, `pcm512x_spi_driver`.
- Study note: unlike the I2C wrapper, there is no per-bus regmap flag tweak; the shared `pcm512x_regmap` is used directly.
