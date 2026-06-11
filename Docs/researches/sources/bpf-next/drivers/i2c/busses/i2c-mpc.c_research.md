# Research: sources/bpf-next/drivers/i2c/busses/i2c-mpc.c

Source group: `group-001911-3918463718f3`
Grouped report: `Docs/researches/groups/group-001911-3918463718f3_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-mpc.c`
- Purpose: interrupt-driven I2C master driver for Freescale/PowerPC MPC52xx/512x/83xx/85xx/86xx-class controllers.
- Core design: `struct mpc_i2c` holds controller state plus an explicit action FSM (`START`, `RESTART`, `READ_BEGIN`, `READ_BYTE`, `WRITE`, `STOP`). `mpc_i2c_do_action()` advances per interrupt; `mpc_i2c_do_intr()` interprets status bits like `CSR_MCF`, `CSR_MAL`, `CSR_RXAK`.
- Clock/config setup is family-specific: divider tables and `setup()` callbacks choose FDR/DFSRR values for 52xx/512x and 8xxx parts. Probe also consumes `clock-frequency`, deprecated timeout bindings, and `fsl,i2c-erratum-a004447`.
- Integration/dependencies: OF/platform driver, optional clock enable, per-SoC helpers (`mpc5xxx_fwnode_get_bus_frequency`, `fsl_get_sys_freq`), Linux I2C recovery API, and PM save/restore of divider registers.
- Recovery behavior is notable: `fsl_i2c_bus_recovery()` selects either `mpc_i2c_fixup()` or erratum-specific `mpc_i2c_fixup_A004447()`, both directly manipulating controller state to unstick SDA/SCL.
- Risks: `mpc_ops` is a mutable global adapter template whose `timeout` is overwritten at probe time before being copied into each instance, so multiple devices with different DT timeout settings could interfere. The FSM/recovery path is subtle, especially around `I2C_M_RECV_LEN` block reads and stop detection after timeouts.
- Study notes: strong reference example for an old-style IRQ FSM married to modern Linux bus-recovery hooks.
