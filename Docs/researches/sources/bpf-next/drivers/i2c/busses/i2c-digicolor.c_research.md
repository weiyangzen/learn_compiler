# Research: sources/bpf-next/drivers/i2c/busses/i2c-digicolor.c

Source group: `group-001908-b28d1be442a8`
Grouped report: `Docs/researches/groups/group-001908-b28d1be442a8_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-digicolor.c`
- Purpose: interrupt-driven finite-state-machine driver for the Conexant Digicolor I2C controller.
- Important symbols/configuration: small command-based register set (`II_COMMAND`, `II_DATA`, `II_INTENABLE`); explicit states (`STATE_START`, `STATE_ADDR`, `STATE_WRITE`, `STATE_READ`, `STATE_STOP`); `clock-frequency` DT property selects bus rate, defaulting to standard mode.
- Dependencies: platform MMIO, one IRQ, a single clock, and Linux I2C core.
- Integration role: `dc_i2c_xfer_msg()` seeds state, enables IRQs, and waits for completion while `dc_i2c_irq()` advances the byte-level transaction.
- Risks: no bus recovery path is visible; timeout is per message and fixed to 100 ms; correct behavior depends on lock-protected state transitions in the IRQ handler, so spurious or missed interrupts will directly surface as stalls or `-EIO`.
