# Research: sources/bpf-next/drivers/i2c/busses/i2c-gxp.c

Source group: `group-001909-fc7cf3d159e6`
Grouped report: `Docs/researches/groups/group-001909-fc7cf3d159e6_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-gxp.c`
- Purpose: HPE GXP platform I2C controller driver with master mode and optional target mode (`CONFIG_I2C_SLAVE`).
- Key symbols: `struct gxp_i2c_drvdata` stores MMIO base, timings, engine index, IRQ/completion state, current message pointers, state machine, and optional registered slave; master states are explicit enum constants (`ADDR_PHASE`, `RDATA_PHASE`, `WDATA_PHASE`, NACK/error/completion).
- Flow/dependencies: master transfers start with `gxp_i2c_start()` and finish via IRQ-driven state transitions in `gxp_i2c_irq_handler()`; global interrupt enable/status are handled through a shared syscon `regmap` (`i2cg_map`), per-engine registers via MMIO, and standard `i2c_slave_event()` when slave mode is enabled.
- Risks/study notes: engine selection is derived from low address bits of the remapped base pointer (`((size_t)drvdata->base & 0xf00) >> 8`), which is a visible fragility; shared global `i2cg_map` means instances coordinate through one syscon; error reporting collapses most controller faults to `-EIO`/`-ENXIO`.
