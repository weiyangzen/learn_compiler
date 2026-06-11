# Research: sources/bpf-next/sound/soc/codecs/tlv320aic3x-spi.c

Source group: `group-004324-9d05c456af3b`
Grouped report: `Docs/researches/groups/group-004324-9d05c456af3b_research.md`

## `sources/bpf-next/sound/soc/codecs/tlv320aic3x-spi.c`
- Purpose: SPI wrapper for TLV320AIC3x variants.
- Important symbols: `aic3x_spi_probe()`, `aic3x_spi_remove()`, `aic3x_spi_id`, `aic3x_of_id`, `aic3x_spi_driver`.
- Dependencies/integration: configures 7-bit + pad-bit SPI regmap and forwards to `aic3x_probe()` using `spi_get_device_id(spi)->driver_data`.
- Risks: probe uses the SPI device ID rather than OF match data; for OF-created devices this makes variant selection depend on SPI core modalias/device-id behavior rather than explicit `.data` entries in `aic3x_of_id`.
- Study notes: transport behavior is otherwise identical to the I2C path.
