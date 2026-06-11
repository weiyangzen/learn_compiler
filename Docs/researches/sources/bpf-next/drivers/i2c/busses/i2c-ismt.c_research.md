# Research: sources/bpf-next/drivers/i2c/busses/i2c-ismt.c

Source group: `group-001910-22f521b83b77`
Grouped report: `Docs/researches/groups/group-001910-22f521b83b77_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-ismt.c`
- Purpose: Intel SMBus Message Transport (iSMT) PCI driver using hardware descriptors, DMA-mapped payload buffers, and completion interrupts.
- Important symbols/config: `struct ismt_desc` is the hardware ABI; `struct ismt_priv` owns the descriptor ring, DMA buffers, interrupt completion, and PCI BAR; `ismt_access()` maps each SMBus protocol to descriptor fields and DMA direction.
- Dependencies/integration: PCI-only, uses coherent DMA for descriptors/logs, MSI preferred with INTx fallback, `smbus_xfer` only, ACPI companion propagation, and exposes broad SMBus functionality including PEC and block process call.
- Risks/study notes: descriptor status decoding in `ismt_process_desc()` is critical for error semantics; data staging uses an aligned temporary buffer inside `priv->buffer`; maximum protocol support is SMBus-centric, so raw combined I2C message semantics are absent.
