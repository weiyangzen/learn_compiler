# Research: sources/bpf-next/arch/sparc/include/asm/pcic.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/pcic.h`
Purpose: register map and platform interface for the JavaEngine 1 PCIC controller on sparc32. `struct linux_pcic` aggregates MMIO bases, `resource`s, `linux_pbm_info`, and interrupt mapping state; the large macro block defines controller register offsets and bitfields, while `CONFIG_PCIC_PCI` gates probe/IRQ/timer entry points versus stubs. Integration is with PCI host bridge setup, low-level IRQ routing, and DVMA/IOTLB management through `pbm.h`; risk is heavy hardware-coupling, with many magic offsets and overlapping bit names (`PCI_DVMA_CONTROL_INACTIVITY_REQ`/`IOTLB_ENABLE` both `(1<<0)`) that require careful interpretation from call sites.
