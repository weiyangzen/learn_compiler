# Research: sources/bpf-next/arch/arm/mach-rpc/irq.c

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-rpc/irq.c`
Implements IOMD interrupt dispatch using precomputed priority tables for high/low/DMA banks, installs irqchips for IRQ/FIQ ranges, and sets the default FIQ handler. Dependencies are IOC/IOMD register layouts and Linux generic IRQ APIs; the dense lookup tables are the key study point because they encode hardware priority ordering instead of scanning bits dynamically.
