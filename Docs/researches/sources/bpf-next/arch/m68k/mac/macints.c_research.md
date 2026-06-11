# Research: sources/bpf-next/arch/m68k/mac/macints.c

Source group: `group-000763-70319ecea3ef`
Grouped report: `Docs/researches/groups/group-000763-70319ecea3ef_research.md`

## `sources/bpf-next/arch/m68k/mac/macints.c`
Sets up the Macintosh IRQ controller and dispatch policy. `mac_init_IRQ()` installs the generic m68k IRQ controller, chains machine-specific masters (OSS/VIA/PSC/Baboon/IOP), and registers an NMI handler; `mac_irq_enable/disable/startup/shutdown` route individual sources to the appropriate backend based on `IRQ_SRC`. This is the interrupt integration layer across the Mac platform code; study should track how source-class 7 means NuBus and 8 means Baboon.
