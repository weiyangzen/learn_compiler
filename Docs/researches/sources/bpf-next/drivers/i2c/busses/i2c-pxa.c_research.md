# Research: sources/bpf-next/drivers/i2c/busses/i2c-pxa.c

Source group: `group-001913-655e0b181407`
Grouped report: `Docs/researches/groups/group-001913-655e0b181407_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-pxa.c`
- Purpose: large multi-variant PXA/Marvell/CE4100/Armada I2C master driver with optional slave mode, IRQ or polling operation, bus recovery, DT/pdata configuration, and per-SoC register layouts.
- Important symbols/config: `struct pxa_i2c` tracks active messages and register pointers chosen from `pxa_reg_layout[]`; master path is driven by `i2c_pxa_do_xfer()` plus IRQ handlers `i2c_pxa_irq_txempty()/rxfull()`, while optional polling uses the same state machine through `i2c_pxa_do_pio_xfer()`; DT properties include `mrvl,i2c-polling` and `mrvl,i2c-fast-mode`, platform data can enable high-speed mode and master code, and recovery uses pinctrl states plus `scl`/`sda` GPIOs.
- Dependencies/integration/risks: integrates with the generic I2C core, optional slave callbacks, clock framework, pinctrl/GPIO recovery, and several SoC-specific compat strings/platform IDs; code is state-machine heavy and mixes master/slave concerns, so risky areas are retry semantics using sentinel negatives like `I2C_RETRY`, interrupt-vs-polling parity, Armada-3700 delayed reset behavior, and the many places where bus ownership or spurious ALD/BED conditions are special-cased.
