# Research: sources/bpf-next/drivers/mfd/cs40l50-spi.c

Source group: `group-002286-356903f1fb94`
Grouped report: `Docs/researches/groups/group-002286-356903f1fb94_research.md`

## `sources/bpf-next/drivers/mfd/cs40l50-spi.c`

- Purpose: SPI equivalent of the I2C wrapper, with the same allocation/setup pattern and common-core handoff.
- Important symbols/configuration: `devm_regmap_init_spi(spi, &cs40l50_regmap)` uses the same exported 32-bit big-endian core regmap; matches `"cs40l50"` and OF compatible `"cirrus,cs40l50"`; uses `cs40l50_pm_ops`.
- Dependencies/integration: integrates with the shared core through `cs40l50_probe()` and `cs40l50_remove()`; only SPI transport details are provided locally.
- Risks: same as the I2C frontend, with no SPI-specific tuning or error handling visible in this wrapper.
- Study notes: the dual frontends show the core was designed to be bus-agnostic once a `regmap` and IRQ number exist.
