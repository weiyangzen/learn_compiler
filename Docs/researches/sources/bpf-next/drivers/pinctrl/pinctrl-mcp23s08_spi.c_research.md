# Research: sources/bpf-next/drivers/pinctrl/pinctrl-mcp23s08_spi.c

Source group: `group-003020-1b65ca7d3580`
Grouped report: `Docs/researches/groups/group-003020-1b65ca7d3580_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-mcp23s08_spi.c`
- Purpose: SPI transport frontend for MCP23S08/S17/S18, including the special multi-device-per-chipselect topology these parts support.
- Important symbols/config: custom `regmap_bus` methods prepend the hardware address byte; `microchip,spi-present-mask` selects which address slots are populated; `struct mcp23s08_driver_data` holds up to 8 chips under one SPI device.
- Dependencies/integration: per-chip regmap setup in `mcp23s08_spi_regmap_init()`, then shared initialization through `mcp23s08_probe_one()`. Registered at `subsys_initcall()` time like the I2C frontend.
- Risks/study notes: all populated address slots share the parent SPI IRQ in visible code; `spi-present-mask` is mandatory and validated strictly; populated chips are assigned from the backing array in reverse fill order, which is harmless but non-obvious when tracing memory.
