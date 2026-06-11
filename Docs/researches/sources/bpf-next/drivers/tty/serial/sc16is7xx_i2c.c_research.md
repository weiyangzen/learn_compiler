# Research: sources/bpf-next/drivers/tty/serial/sc16is7xx_i2c.c

Source group: `group-003387-bb41c80e4280`
Grouped report: `Docs/researches/groups/group-003387-bb41c80e4280_research.md`

## `sources/bpf-next/drivers/tty/serial/sc16is7xx_i2c.c`
- Purpose: I2C transport wrapper for the SC16IS7xx core.
- Important symbols/configuration: `sc16is7xx_i2c_probe()` clones `sc16is7xx_regcfg`, sets per-port `name`, `read_flag_mask`, and `write_flag_mask`, creates one regmap per UART channel with `devm_regmap_init_i2c()`, then calls `sc16is7xx_probe()`.
- Dependencies: I2C core, regmap-I2C backend, device match data, the common SC16IS7xx namespace imports.
- Integration role: this file contributes only bus wiring and device ID tables; all UART behavior is delegated to `sc16is7xx.c`.
- Risks: regmap creation errors are deferred to common probe by storing `ERR_PTR`s in the array; no extra bus-specific recovery exists here.
- Study notes: compare with the SPI variant to see how channel selection is encoded differently per bus.
