# Research: sources/bpf-next/drivers/i2c/busses/i2c-ibm_iic.c

Source group: `group-001909-fc7cf3d159e6`
Grouped report: `Docs/researches/groups/group-001909-fc7cf3d159e6_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-ibm_iic.c`
- Purpose: IBM PPC4xx IIC controller driver supporting normal transfers plus a bit-banged SMBus-quick emulation path for zero-length transactions.
- Key symbols: module params `iic_force_poll` and `iic_force_fast`; `iic_dev_init/reset()`, `iic_wait_for_tc()`, `iic_xfer_bytes()`, and `iic_smbus_quick()` define the main controller lifecycle; debug macros and optional register dumps are compiled from `DBG_LEVEL`.
- Flow/dependencies: probe maps OF MMIO, optionally requests IRQ, derives clock divider from OF `clock-frequency`, initializes controller, then registers a standard `i2c_adapter`; transfers validate all messages share the same address, ensure bus-free state, program address registers, and send up to 4 bytes per hardware chunk with optional repeated start across messages.
- Risks/study notes: zero-length transfers force the controller into reset and manually wiggle SDA/SCL through `directcntl`, then fully reinitialize hardware afterward; polling mode checks `signal_pending(current)` and can abort with `-ERESTARTSYS`; error recovery relies heavily on reset and buffer flushes when `EXTSTS_BCS` is not free.
