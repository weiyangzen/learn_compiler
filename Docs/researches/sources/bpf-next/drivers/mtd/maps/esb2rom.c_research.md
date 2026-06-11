# Research: sources/bpf-next/drivers/mtd/maps/esb2rom.c

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/maps/esb2rom.c`
- Intel ESB/ESB2 firmware-hub ROM-window map driver. Key configuration symbols are `BIOS_CNTL`, `FWH_DEC_EN1`, and the `FWH_*` window masks used to compute how much of the top address space is decoded.
- It depends on PCI register control, a 4 MiB downward bias to expose FWH lock registers, and generic probe types. Study notes: it refuses to enable write access if BIOS lock policy blocks it; like the other legacy southbridge drivers, it uses single-instance global state and a manual first-match init path instead of full PCI driver registration.
