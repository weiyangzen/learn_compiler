# Research: sources/bpf-next/arch/alpha/kernel/sys_eiger.c

Source group: `group-000679-ca5b02064dc2`
Grouped report: `Docs/researches/groups/group-000679-ca5b02064dc2_research.md`

## `sources/bpf-next/arch/alpha/kernel/sys_eiger.c`
- Eiger machine-vector code for Tsunami-based systems with a larger IRQ space and console-assigned PCI interrupts.
- Important symbols: `eiger_irq_type`, `eiger_device_interrupt`, `eiger_srm_device_interrupt`, `eiger_map_irq`, `eiger_swizzle`, vector `eiger_mv`.
- Dependencies/integration: uses Tsunami core init, ISA DMA/PIC setup, I/O ports `0x500/0x502/0x510+` for interrupt control, and PCI config `PCI_INTERRUPT_LINE` as firmware-provided truth.
- Risks/study notes: interrupt path distinguishes PCI vs ISA by probing a master interrupt register instead of trusting the PAL vector; swizzle logic depends on “backplane bridge count” bits from port `0x502`; PCI IRQ mapping trusts SRM values after subtracting `0x80`.
