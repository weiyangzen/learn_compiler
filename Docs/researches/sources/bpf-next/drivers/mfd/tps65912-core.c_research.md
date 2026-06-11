# Research: sources/bpf-next/drivers/mfd/tps65912-core.c

Source group: `group-002296-93dc5b7ee173`
Grouped report: `Docs/researches/groups/group-002296-93dc5b7ee173_research.md`

## `sources/bpf-next/drivers/mfd/tps65912-core.c`
- Purpose: shared core for TPS65912x, exporting regmap configuration and a `tps65912_device_init()` helper used by both I2C and SPI transport drivers.
- Important symbols/config: `tps65912_cells[]` creates regulator and GPIO children; `tps65912_irqs[]` spans 4 interrupt status banks; `tps65912_regmap_config` is exported and marks `TPS65912_INT_STS..TPS65912_GPIO5` volatile.
- Dependencies: regmap-irq, MFD core, shared `struct tps65912` definition from the header.
- Integration role: transport-specific frontends only need to allocate `struct tps65912`, create a regmap, then call `tps65912_device_init()`.
- Risks: no variant probing or optional child logic here; correctness is delegated to header constants and transport setup.
- Study notes: this is a good example of transport/core split done cleanly with a reusable init helper.
