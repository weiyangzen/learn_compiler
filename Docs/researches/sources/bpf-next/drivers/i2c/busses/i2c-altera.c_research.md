# Research: sources/bpf-next/drivers/i2c/busses/i2c-altera.c

Source group: `group-001906-1e1ab6e3a03c`
Grouped report: `Docs/researches/groups/group-001906-1e1ab6e3a03c_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-altera.c`
Purpose: platform driver for Altera Soft IP I2C hardware. It programs timing registers from the peripheral clock, uses threaded IRQs plus FIFO servicing for transfers, and exposes a full master adapter.

Important symbols: `struct altr_i2c_dev`, IRQ helpers (`altr_i2c_isr_quick`, `altr_i2c_isr`), FIFO helpers, `altr_i2c_xfer_msg()`, and `altr_i2c_probe()`. Dependencies: MMIO resources, clock framework, firmware/device properties (`fifo-size`, `clock-frequency`), threaded IRQs, and I2C core APIs. Integration role: concrete SoC/platform host driver rather than a reusable algorithm helper. Risks/study notes: interrupt mask naming mixes ISR/ISER constants in places, but values are aligned; transfer completion relies on both completion timeout and post-finish idle polling, so failures can leave useful signals in `msg_err` vs core status.
