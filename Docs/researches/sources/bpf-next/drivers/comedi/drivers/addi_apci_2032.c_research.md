# Research: sources/bpf-next/drivers/comedi/drivers/addi_apci_2032.c

Source group: `group-001200-ce7a3177c5a4`
Grouped report: `Docs/researches/groups/group-001200-ce7a3177c5a4_research.md`

## `sources/bpf-next/drivers/comedi/drivers/addi_apci_2032.c`
- Purpose: driver for APCI-2032, a 32-channel DO board with watchdog and optional async interrupt reporting for two hardware error sources (`VCC`, `CC`).
- Key symbols: `struct apci2032_int_private`, DO and interrupt `insn_bits`, async command functions `apci2032_int_cmdtest/cmd/cancel`, `apci2032_interrupt()`, `apci2032_reset()`.
- Dependencies: COMEDI PCI, shared watchdog helper, async buffer/event APIs.
- Integration role: creates DO subdevice, watchdog subdevice, and a DI-like interrupt-status subdevice; if IRQ is available, the latter becomes `SDF_CMD_READ | SDF_PACKED` and can stream 2-bit event samples.
- Risks:
  - Interrupt sources are level-sensitive and intentionally not re-enabled once triggered, so async users must expect latching/one-shot behavior until reset/cancel.
  - Private async state is manually `kfree()`'d in detach rather than auto-freed through subdevice private helpers.
