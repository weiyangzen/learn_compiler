# Research: sources/bpf-next/arch/arm/mach-mv78xx0/common.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mv78xx0/common.c`
- Core MV78xx0 SoC support. It derives core index and clocks from strap registers, installs per-core MMIO mappings, registers the fixed `tclk`, initializes EHCI/GE/I2C/SATA/UART/XOR/CESA helpers, initializes MBUS/timer base, prints SoC identity, and implements software reset.
- Dependencies: Orion platform helpers, MBUS, Feroceon L2, strap register definitions from `mv78xx0.h`. Risks/study notes: clock calculation is strap-decoded and panics on unknown values; `mv78xx0_map_io()` chooses different physical core-register windows depending on the running core.
