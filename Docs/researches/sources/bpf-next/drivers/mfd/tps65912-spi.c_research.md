# Research: sources/bpf-next/drivers/mfd/tps65912-spi.c

Source group: `group-002296-93dc5b7ee173`
Grouped report: `Docs/researches/groups/group-002296-93dc5b7ee173_research.md`

## `sources/bpf-next/drivers/mfd/tps65912-spi.c`
- Purpose: SPI transport frontend for TPS65912x, mirroring the I2C frontend.
- Important symbols/config: probe uses `devm_regmap_init_spi()` instead of I2C, stores `spi->irq`, and defers to `tps65912_device_init()`.
- Dependencies: SPI, regmap, shared core symbols, DT compatible `"ti,tps65912"`.
- Integration role: provides the same child/IRQ topology as the I2C driver but over SPI transport.
- Risks: same as I2C sibling; transport-specific CRC/framing is not handled here, so regmap SPI defaults must match hardware protocol.
- Study notes: the symmetry between I2C/SPI frontends makes the shared core the main place to study behavior.
