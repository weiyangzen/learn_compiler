# Research: sources/bpf-next/drivers/mcb/Kconfig

Source group: `group-002073-7dadae4a5a4d`
Grouped report: `Docs/researches/groups/group-002073-7dadae4a5a4d_research.md`

## `sources/bpf-next/drivers/mcb/Kconfig`
- Build-time entry point for MEN Chameleon Bus support. `MCB` gates the subsystem, with optional carrier drivers `MCB_PCI` and `MCB_LPC`.
- Important configuration: `MCB` depends on `HAS_IOMEM`; `MCB_PCI` adds a PCI-based carrier; `MCB_LPC` adds a non-PCI/LPC carrier. Module names are documented as `mcb.ko`, `mcb-pci.ko`, and `mcb-lpc.ko`.
- Study notes: this file is purely capability/config wiring; actual device discovery and bus behavior live in `mcb-core.c`, `mcb-parse.c`, and the carrier drivers.
