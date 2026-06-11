# Research: sources/bpf-next/drivers/i2c/busses/i2c-img-scb.c

Source group: `group-001909-fc7cf3d159e6`
Grouped report: `Docs/researches/groups/group-001909-fc7cf3d159e6_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-img-scb.c`
- Purpose: complex IMG SCB I2C host driver supporting multiple execution modes: raw line override, interrupt-driven atomic commands, FIFO-backed automatic transfers, and fixed command sequences for reset/stop.
- Key symbols: `struct img_i2c` holds adapter, clocks, current copied message, mode, interrupt mask, accumulated line status, completion/timer state, atomic-command state, and PM/runtime details; mode enums and register/interrupt/line-status macros define most of the control logic.
- Flow/dependencies: `img_i2c_xfer()` chooses atomic mode for zero-byte writes or `I2C_M_IGNORE_NAK`, otherwise automatic FIFO mode; ISR dispatches by mode (`img_i2c_atomic`, `img_i2c_auto`, `img_i2c_sequence`, `img_i2c_raw`), with a timer checking abort conditions in automatic mode; init computes timing/prescale/filter values from clocks and DT `clock-frequency`, then performs a synchronous reset sequence.
- Risks/study notes: fatal SCL-low timeout moves the driver to `MODE_FATAL`, after which future transfers refuse service; repeated-start control depends on `SCB_CONTROL_TRANSACTION_HALT`, and the comments explain subtle version-specific behavior worth reading before changing ISR logic; runtime PM and clock gating are intertwined with completion ordering.
