# Research: sources/bpf-next/drivers/uio/uio_sercos3.c

Source group: `group-003397-2040a6d3d30d`
Grouped report: `Docs/researches/groups/group-003397-2040a6d3d30d_research.md`

## `sources/bpf-next/drivers/uio/uio_sercos3.c`
- Purpose: UIO PCI driver for the Automata Sercos III card, with kernel-side interrupt masking/unmasking around a cached enable register.
- Important symbols: `struct sercos3_priv`, `IER0_OFFSET`, `ISR0_OFFSET`, `sercos3_disable_interrupts()`, `sercos3_enable_interrupts()`, `sercos3_irqcontrol()`.
- Dependencies/integration: maps PCI BARs 0,2,3,4,5 into `info.mem[0..4]`; uses BAR 4 (`mem[3]`) for interrupt status/enable accesses; registers shared IRQ with UIO core.
- Risks/study notes: file comment already documents race risk if userspace writes the interrupt-enable register directly; setup/unwind is manual across five BAR mappings; failures collapse to `-ENODEV`, losing detail.
