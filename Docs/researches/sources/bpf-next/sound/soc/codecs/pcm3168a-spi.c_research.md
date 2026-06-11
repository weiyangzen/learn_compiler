# Research: sources/bpf-next/sound/soc/codecs/pcm3168a-spi.c

Source group: `group-004301-01e9aa7af716`
Grouped report: `Docs/researches/groups/group-004301-01e9aa7af716_research.md`

## `sources/bpf-next/sound/soc/codecs/pcm3168a-spi.c`
- SPI front-end for PCM3168A with the same role as the I2C file: create regmap, call core probe/remove, expose DT matching, and bind runtime PM ops from the core.
- Important symbols: `pcm3168a_spi_probe()`, `pcm3168a_spi_remove()`, `pcm3168a_spi_id`, `pcm3168a_of_match`, `pcm3168a_spi_driver`.
- Study note: the bus files are interchangeable shells around the shared ASoC implementation; all format/TDM/power logic is elsewhere.
