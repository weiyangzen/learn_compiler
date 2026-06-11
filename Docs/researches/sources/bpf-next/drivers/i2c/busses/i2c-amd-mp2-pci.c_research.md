# Research: sources/bpf-next/drivers/i2c/busses/i2c-amd-mp2-pci.c

Source group: `group-001906-1e1ab6e3a03c`
Grouped report: `Docs/researches/groups/group-001906-1e1ab6e3a03c_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-amd-mp2-pci.c`
Purpose: PCI communication driver for AMD MP2 hardware. It owns the shared MMIO mailbox, IRQ handling, DMA vs inline payload selection, runtime PM setup, and callback registration for up to two logical buses.

Important symbols: `struct amd_mp2_dev`, mailbox helpers (`amd_mp2_cmd`, `amd_mp2_rw`, `amd_mp2_bus_enable_set`), event processing (`amd_mp2_process_event`), callback registry, and PCI probe/remove/PM methods. Dependencies: `i2c-amd-mp2.h`, PCI/MSI/MSI-X or shared IRQs, DMA mapping, and a paired platform driver that supplies per-bus adapters. Integration role: lower half of a split driver architecture; it is not itself an I2C adapter. Risks/study notes: a single `c2p_lock` serializes both buses because they share one outbound mailbox; unlock protection only warns on mismatched bus IDs; timeouts must explicitly clear `reqcmd` and release the mailbox lock.
