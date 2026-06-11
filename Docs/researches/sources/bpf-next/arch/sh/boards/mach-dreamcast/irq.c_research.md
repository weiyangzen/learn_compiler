# Research: sources/bpf-next/arch/sh/boards/mach-dreamcast/irq.c

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/sh/boards/mach-dreamcast/irq.c`
Implements Dreamcast Holly/System ASIC interrupt demultiplexing. It defines an `irq_chip` that masks/unmasks/acks hardware-event bits in EMR/ESR registers, maps SH IRQ 13/11/9 to virtual event IRQs in `systemasic_irq_demux()`, and allocates those descriptors in `systemasic_irq_init()`; dependencies are Dreamcast sysasic event numbering and generic IRQ APIs. Integration role is the core interrupt translation layer for Dreamcast peripherals; risks are correctness of event-bit mapping and register addressing, since the whole platform IRQ model depends on it.
