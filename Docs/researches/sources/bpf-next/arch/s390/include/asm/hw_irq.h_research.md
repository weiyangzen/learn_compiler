# Research: sources/bpf-next/arch/s390/include/asm/hw_irq.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/hw_irq.h`
Tiny declaration header for architecture interrupt initialization paths: `init_airq_interrupts()` and `init_cio_interrupts()`. Dependencies are MSI and PCI headers, indicating this is part of I/O interrupt bring-up. No inline logic is visible here.
