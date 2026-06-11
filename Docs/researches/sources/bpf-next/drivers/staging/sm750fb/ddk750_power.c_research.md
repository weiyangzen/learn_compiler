# Research: sources/bpf-next/drivers/staging/sm750fb/ddk750_power.c

Source group: `group-003350-9a9c555e0cfb`
Grouped report: `Docs/researches/groups/group-003350-9a9c555e0cfb_research.md`

## `sources/bpf-next/drivers/staging/sm750fb/ddk750_power.c`
- Purpose: power/gating control for SM750 blocks, including DPMS, chip power mode, and gate bits for 2D/DMA/GPIO/I2C engines.
- Important symbols: `ddk750_set_dpms()`, `sm750_set_power_mode()`, `sm750_set_current_gate()`, `sm750_enable_2d_engine()`, `sm750_enable_dma()`, `sm750_enable_gpio()`, `sm750_enable_i2c()`.
- Dependencies/integration: used by chip init and display control code; writes `POWER_MODE_CTRL`, gate registers, `SYSTEM_CTRL`, and `CRT_DISPLAY_CTRL`.
- Risks: behavior diverges for SM750LE versus other chips. Gate updates depend on the current power mode, so wrong mode selection can target the wrong register bank.
- Study notes: this file is the simplest place to understand engine gating before reading broader init/display flows.
