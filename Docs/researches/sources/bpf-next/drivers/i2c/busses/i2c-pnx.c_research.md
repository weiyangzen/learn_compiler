# Research: sources/bpf-next/drivers/i2c/busses/i2c-pnx.c

Source group: `group-001913-655e0b181407`
Grouped report: `Docs/researches/groups/group-001913-655e0b181407_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-pnx.c`
- Purpose: interrupt-driven master driver for Philips/NXP PNX010x/PNX4008 I2C hardware with explicit FIFO/status register programming and clock-divider setup from the input clock.
- Important symbols/config: `struct i2c_pnx_algo_data` carries MMIO base, completion state, clock, IRQ, and adapter; transfer flow is `i2c_pnx_xfer()` -> `i2c_pnx_start()` -> IRQ-driven `i2c_pnx_master_xmit()/rcv()`; probe reads DT `clock-frequency`, programs `CKH/CKL`, requests IRQ, and registers a numbered adapter.
- Dependencies/integration/risks: depends on platform resources, clock framework, DT, and simple PM ops that just gate the clock; only 7-bit addresses are supported and 10-bit requests fail early; timeout/reset recovery is local and somewhat blunt (`mcntrl_reset` plus FIFO flush by reset), so study interaction between `mif.order`, dummy TX for reads, and completion signaling.
