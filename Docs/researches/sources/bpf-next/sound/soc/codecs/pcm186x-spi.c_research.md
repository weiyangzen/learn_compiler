# Research: sources/bpf-next/sound/soc/codecs/pcm186x-spi.c

Source group: `group-004301-01e9aa7af716`
Grouped report: `Docs/researches/groups/group-004301-01e9aa7af716_research.md`

## `sources/bpf-next/sound/soc/codecs/pcm186x-spi.c`
- SPI transport shim for the TI PCM1862/63/64/65 ADC family. It matches DT compatibles and SPI IDs, builds a `regmap` with `pcm186x_regmap`, then hands off to shared core init via `pcm186x_probe()`.
- Important symbols: `pcm186x_of_match`, `pcm186x_spi_id`, `pcm186x_spi_probe()`, `module_spi_driver(pcm186x_spi_driver)`. Dependencies are Linux SPI, OF matching, regmap SPI helpers, and the shared definitions in `pcm186x.h`.
- Integration/risk notes: all device-specific behavior lives in the core file; this file mainly selects `enum pcm186x_type` from `driver_data`. The visible core ignores the `irq` argument, so `spi->irq` is currently just forwarded, not used here.
