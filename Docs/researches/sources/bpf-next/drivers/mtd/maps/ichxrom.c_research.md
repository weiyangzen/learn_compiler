# Research: sources/bpf-next/drivers/mtd/maps/ichxrom.c

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/maps/ichxrom.c`
- Intel ICHx firmware-hub ROM-window driver with the same overall pattern as `esb2rom.c` but older register layout (`BIOS_CNTL`, `FWH_DEC_EN1`, `FWH_DEC_EN2`). The main logic computes decoded top-of-memory coverage, subtracts 4 MiB to reach lock registers, ioremaps the window, and probes at 64 KiB boundaries.
- Dependencies are PCI config space plus CFI/JEDEC map probing. Study note: this file is a representative legacy “find one matching southbridge and scan” driver; risks are again single-window global state and fragile dependence on chipset decode bits.
