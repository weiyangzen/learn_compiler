# Research: sources/bpf-next/drivers/i2c/busses/i2c-at91-slave.c

Source group: `group-001907-2e09848ac3ff`
Grouped report: `Docs/researches/groups/group-001907-2e09848ac3ff_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-at91-slave.c`
- Purpose: optional AT91 slave-mode support behind `CONFIG_I2C_AT91_SLAVE_EXPERIMENTAL`, implementing IRQ-driven `i2c_slave_event()` callbacks and adapter slave registration.
- Important symbols/config: `atmel_twi_interrupt_slave()`, `at91_reg_slave()`, `at91_unreg_slave()`, `at91_init_twi_bus_slave()`, algorithm `at91_twi_algorithm_slave`, use of `dev->smr`/`dev->slave`.
- Dependencies/integration: plugs into the shared core probe path via `at91_twi_probe_slave()` and shared `at91_init_twi_bus()` reset flow; relies on runtime PM to keep the clock on while registered as a slave.
- Risks/study notes: only 7-bit slave addresses are accepted (`I2C_CLIENT_TEN` rejected); slave state is minimal and relies on hardware `SVACC`/`EOSACC` sequencing; unregister resets the controller, so any in-flight host interaction is forcibly dropped.
