# Research: sources/bpf-next/drivers/mtd/maps/ck804xrom.c

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/maps/ck804xrom.c`
- Nvidia CK804/MCP55 BIOS ROM-window map driver. Important symbols are `DEV_CK804`/`DEV_MCP55`, the per-chipset config-space sizing logic, and the same 64 KiB scanning/probe loop pattern used in the other ROM-window drivers.
- It depends on PCI config registers `0x88/0x8c/0x90` for window sizing and `0x6d` for write-enable, then generic CFI/JEDEC probing. Visible risks are the highly chipset-specific window assumptions, disabled normal PCI driver registration (`#if 0`), and single-window global state.
