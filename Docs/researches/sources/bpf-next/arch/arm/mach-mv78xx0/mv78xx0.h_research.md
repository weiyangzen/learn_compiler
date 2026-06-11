# Research: sources/bpf-next/arch/arm/mach-mv78xx0/mv78xx0.h

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mv78xx0/mv78xx0.h`
- Central MV78xx0 hardware map header. It defines register windows, per-core and shared MMIO bases, PCIe apertures, SRAM/MBUS constants, device IDs, revision IDs, and many subsystem base addresses.
- Study note: almost every source in this directory depends on it; it is the main compile-time hardware contract.
