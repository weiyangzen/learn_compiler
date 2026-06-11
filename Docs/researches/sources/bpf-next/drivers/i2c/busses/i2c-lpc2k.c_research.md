# Research: sources/bpf-next/drivers/i2c/busses/i2c-lpc2k.c

Source group: `group-001910-22f521b83b77`
Grouped report: `Docs/researches/groups/group-001910-22f521b83b77_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-lpc2k.c`
- Purpose: NXP LPC2xxx/LPC17xx-style controller-mode I2C driver using the hardware status-code state machine and IRQ-driven message progression.
- Important symbols/config: `struct lpc2k_i2c` stores current `i2c_msg`, status, waitqueue, and last-message flag; `i2c_lpc2k_pump_msg()` is the core status decoder keyed on documented controller states (`M_START`, `MX_ADDR_W_ACK`, `MR_DATA_R_ACK`, etc.).
- Dependencies/integration: DT/platform driver with clock-derived duty-cycle programming, IRQ requested then normally disabled until a transfer starts, and suspend/resume that simply toggles the clock and resets the block.
- Risks/study notes: handling of `I2C_M_NOSTART` and repeated messages is explicit and worth tracing when debugging combined transfers; arbitration-clear logic forces STOP then polls for idle; unexpected status codes collapse to `-EIO`, so field debugging usually starts from the captured `I2STAT` value.
