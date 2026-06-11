# Research: sources/bpf-next/drivers/media/pci/netup_unidvb/netup_unidvb_i2c.c

Source group: `group-002170-5a782bb34b80`
Grouped report: `Docs/researches/groups/group-002170-5a782bb34b80_research.md`

## `sources/bpf-next/drivers/media/pci/netup_unidvb/netup_unidvb_i2c.c`
- Purpose: custom interrupt-driven I2C master for the NetUP board’s internal buses, exposing two Linux `i2c_adapter`s backed by MMIO FIFOs and waitqueue-driven transfer completion.
- Important symbols/config: bus base offsets (`NETUP_I2C_BUS0_ADDR`, `NETUP_I2C_BUS1_ADDR`), timeout `NETUP_I2C_TIMEOUT`, TWI/FIFO bitfields, packed register layouts (`netup_i2c_fifo_regs`, `netup_i2c_regs`), state machine transitions in `netup_i2c_interrupt()` and `netup_i2c_xfer()`.
- Dependencies/integration: uses `netup_unidvb.h` for `struct netup_i2c` state and enum values, ties into the shared PCI ISR through `netup_i2c_interrupt()`, and is registered by `netup_i2c_register()` during core probe before frontend attach.
- Risks/study notes: only the interrupt path advances the state machine, so lost IRQs become transfer timeouts; `netup_i2c_xfer()` only handles the implemented synchronous patterns, not advanced I2C features; reset is aggressive and silently used when state is not `STATE_DONE`.
