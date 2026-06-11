# Research: sources/bpf-next/drivers/i2c/busses/i2c-designware-slave.c

Source group: `group-001908-b28d1be442a8`
Grouped report: `Docs/researches/groups/group-001908-b28d1be442a8_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-designware-slave.c`
- Purpose: DW slave-mode registration and interrupt handling.
- Important symbols/configuration: `i2c_dw_reg_slave()` switches a controller into slave mode after taking the shared hardware lock; `i2c_dw_isr_slave()` maps DW interrupts to `i2c_slave_event()` callbacks; `i2c_dw_configure_slave()` enables slave functionality unless the controller is in polling mode.
- Dependencies: shared DW state/PM/IRQ infrastructure and Linux I2C slave framework.
- Integration role: optional companion to the master driver, enabled only when `CONFIG_I2C_SLAVE` is set.
- Risks: not available in polling mode; unregistration relies on `synchronize_irq()` after masking interrupts and clearing `dev->slave`; runtime PM in `i2c_dw_reg_slave()` is not paired in the same function, so correctness depends on the unregister path.
