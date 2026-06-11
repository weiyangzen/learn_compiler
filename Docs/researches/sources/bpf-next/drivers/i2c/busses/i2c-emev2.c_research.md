# Research: sources/bpf-next/drivers/i2c/busses/i2c-emev2.c

Source group: `group-001908-b28d1be442a8`
Grouped report: `Docs/researches/groups/group-001908-b28d1be442a8_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-emev2.c`
- Purpose: Renesas EMEV2 I2C controller driver with both master transfers and optional slave mode callbacks.
- Important symbols/configuration: `em_i2c_reset()` programs controller mode and reenables the block; `__em_i2c_xfer()` performs start/address/data/stop sequencing around `em_i2c_wait_for_event()`; slave support is implemented in `em_i2c_slave_irq()` and registered through `.reg_slave/.unreg_slave`.
- Dependencies: platform MMIO/IRQ/clock resources and Linux I2C master/slave frameworks.
- Integration role: interrupt completion is shared between master and slave paths; the driver registers a single platform adapter with retries and timeout configured in probe.
- Risks: a busy bus immediately returns `-EAGAIN`; timeout/arbitration failures reset the whole controller; slave and master share the same IRQ/status registers, so study the interrupt path carefully when changing either mode.
