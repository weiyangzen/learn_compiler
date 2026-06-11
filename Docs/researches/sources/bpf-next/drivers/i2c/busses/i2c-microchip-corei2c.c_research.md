# Research: sources/bpf-next/drivers/i2c/busses/i2c-microchip-corei2c.c

Source group: `group-001911-3918463718f3`
Grouped report: `Docs/researches/groups/group-001911-3918463718f3_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-microchip-corei2c.c`
- Purpose: platform I2C master driver for Microchip CoreI2C/MPFS hardware, exposing `i2c_adapter` operations plus a custom `smbus_xfer`.
- Core state lives in `struct mchp_corei2c_dev`: MMIO base, clock, current message queue, completion, cached ISR status, message progress, and repeated-start bookkeeping.
- Important flow: `mchp_corei2c_xfer()` primes the first message, raises `CTRL_STA`, then the IRQ FSM (`mchp_corei2c_isr()` -> `mchp_corei2c_handle_isr()`) advances through status codes like `STATUS_M_START_SENT`, `STATUS_M_TX_DATA_ACK`, `STATUS_M_RX_DATA_NACKED`.
- Configuration: clock divider is derived from `clk_get_rate(i2c_clk) / bus_clk_rate`, programmed via `mchp_corei2c_set_divisor()`. Probe reads `clock-frequency`, defaults to 100 kHz, and rejects rates above 400 kHz.
- Dependencies/integration: Linux platform, clock, MMIO, IRQ, and I2C core APIs; DT compatibles are `"microchip,mpfs-i2c"` and `"microchip,corei2c-rtl-v7"`.
- Risks: repeated-start policy is tied to `next_msg->flags & I2C_M_RD`, so multi-message sequences that require restart before a write are not obviously represented. `mchp_corei2c_smbus_xfer()` returns success for `I2C_SMBUS_QUICK` without issuing hardware I/O, which looks like a visible functional gap.
- Study notes: this driver is a compact example of a status-register-driven I2C master FSM. The SMBus emulation is hand-built on top of raw `i2c_msg` arrays rather than `i2c_smbus_xfer_emulated()`.
