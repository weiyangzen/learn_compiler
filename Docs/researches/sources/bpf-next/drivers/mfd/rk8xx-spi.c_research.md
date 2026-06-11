# Research: sources/bpf-next/drivers/mfd/rk8xx-spi.c

Source group: `group-002293-768efe520d25`
Grouped report: `Docs/researches/groups/group-002293-768efe520d25_research.md`

## `sources/bpf-next/drivers/mfd/rk8xx-spi.c`
- Purpose: SPI transport frontend for RK806 only, implementing the RK806 wire protocol and then reusing the common RK8xx core.
- Important symbols/config: custom bus helpers `rk806_spi_bus_write()` and `rk806_spi_bus_read()` emit a command byte with encoded transfer length and CRC-disable bit; SPI regmap uses 16-bit register addresses and a volatility table for enable/interrupt ranges.
- Dependencies: SPI core, regmap custom bus API, and `rk8xx_probe()` from the shared core.
- Integration role: probe creates a custom regmap over SPI and invokes `rk8xx_probe(&spi->dev, RK806_ID, spi->irq, regmap)`.
- Risks: only value sizes up to `RK806_CMD_LEN_MSK + 1` are allowed by the transport; CRC is explicitly disabled in command encoding; this frontend supports only RK806, so using it with another compatible would misprogram the bus.
- Study notes: unlike the I2C frontend, the transport protocol itself is the interesting part here, especially the split between the command byte and the subsequent address/value transfer.
