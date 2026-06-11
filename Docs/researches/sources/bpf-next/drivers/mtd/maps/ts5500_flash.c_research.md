# Research: sources/bpf-next/drivers/mtd/maps/ts5500_flash.c

Source group: `group-002333-da3e6454fa68`
Grouped report: `Docs/researches/groups/group-002333-da3e6454fa68_research.md`

## `sources/bpf-next/drivers/mtd/maps/ts5500_flash.c`
- Purpose: fixed-window flash map driver for the TS-5500 board, exporting BIOS and two resident flash disk regions as partitions.
- Key symbols/config: `ts5500_map` hard-codes a 2 MiB, 8-bit window at `0x09400000`; probe order is `"jedec_probe"` then `"map_rom"`; `ts5500_partitions[]` defines `Drive A`, `BIOS`, and `Drive B`.
- Dependencies/integration/risk: depends only on `ioremap()`, MTD map probing, and static partition registration. Risk is simplicity: no memory-region reservation, no parser-based partitioning, and no error handling around `mtd_device_register()`.
