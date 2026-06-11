# Research: sources/bpf-next/drivers/i2c/muxes/i2c-mux-mule.c

Source group: `group-001917-917248caca0d`
Grouped report: `Docs/researches/groups/group-001917-917248caca0d_research.md`

## `sources/bpf-next/drivers/i2c/muxes/i2c-mux-mule.c`
- Purpose: mux driver for Theobroma Mule firmware, using a special config register on the parent device to route emulated I2C devices.
- Important symbols: config register constants `MULE_I2C_MUX_CONFIG_REG`/`MULE_I2C_MUX_DEFAULT_DEV`; callbacks `mule_i2c_mux_select()` and `mule_i2c_mux_deselect()`; cleanup action `mule_i2c_mux_remove()`.
- Configuration/data flow: each child DT node’s `reg` becomes a device selector; probe performs write/readback on config register to detect older firmware with incomplete mux support.
- Dependencies: parent client regmap, generic mux core with `I2C_MUX_LOCKED`, OF child iteration, devm action cleanup.
- Integration role: firmware-specific mux that may selectively expose only supported child devices depending on Mule firmware capabilities.
- Risks: “old firmware” detection is heuristic (`readback != default`); unsupported child devices are only warned and skipped, so topology can degrade silently.
- Study notes: unlike most mux drivers, this one actively probes mux feature support per child before adding adapters.
