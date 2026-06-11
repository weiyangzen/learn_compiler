# Research: sources/bpf-next/arch/sh/include/mach-landisk/mach/iodata_landisk.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/mach-landisk/mach/iodata_landisk.h`
LANDISK board MMIO and interrupt map for USB, ATA/FATA, LEDs, power, and PCI interrupts, plus `init_landisk_IRQ()`. It also installs board I/O helpers via `__IO_PREFIX`; study note: nearly every constant is a bare address or event code, so driver safety depends on centralizing access through board support.
