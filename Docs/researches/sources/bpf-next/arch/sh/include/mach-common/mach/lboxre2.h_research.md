# Research: sources/bpf-next/arch/sh/include/mach-common/mach/lboxre2.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/mach-common/mach/lboxre2.h`
L-BOX RE2 board IRQ definitions using `evt2irq()`, one board IRQ init prototype, and `__IO_PREFIX` setup for generic SH I/O helpers. The file is small but fixes the board’s interrupt numbering contract for CF, Ethernet, and PCI INTA/INTD lines.
