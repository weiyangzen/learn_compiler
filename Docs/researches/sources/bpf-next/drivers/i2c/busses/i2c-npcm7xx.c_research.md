# Research: sources/bpf-next/drivers/i2c/busses/i2c-npcm7xx.c

Source group: `group-001912-0a9284e75dfa`
Grouped report: `Docs/researches/groups/group-001912-0a9284e75dfa_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-npcm7xx.c`
- Purpose: full-featured Nuvoton NPCM7xx/8xx I2C controller driver supporting master, optional slave mode, FIFO, PEC/block SMBus semantics, recovery, and debug counters. `struct npcm_i2c` is a large software state machine spanning master/slave roles.
- Key symbols/config: timing tables (`smb_timing_*`), per-SoC data (`npxm7xx_i2c_data`, `npxm8xx_i2c_data`), banked register access, state handlers like `npcm_i2c_irq_handle_*`, `npcm_i2c_master_xfer()`, and recovery via `npcm_i2c_recovery_tgclk()`. OF supplies `clock-frequency`; syscon `nuvoton,sys-mgr` initializes segment routing.
- Dependencies/integration/risk: integrates with platform bus, clk, syscon/regmap, `i2c_adapter_quirks`, optional `CONFIG_I2C_SLAVE`, bus recovery, and debugfs counters. Highest-risk areas are the interrupt/state-machine complexity, FIFO threshold/LAST-bit handling, mixed master/slave reuse of hardware state, and recovery paths that depend on hardware line sampling and re-sync sequences.
