# Research: sources/bpf-next/drivers/mtd/maps/amd76xrom.c

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/maps/amd76xrom.c`
- Southbridge BIOS ROM-window map driver for AMD76x/AMD8111. Core structures are `amd76xrom_window`, `amd76xrom_map_info`, the ROM scanning loop in `amd76xrom_init_one()`, and cleanup in `amd76xrom_cleanup()`.
- It depends on PCI config-space register twiddling, `request_resource()`, `ioremap()`, and generic `do_map_probe("cfi_probe"/"jedec_probe")`. Study notes: it enables BIOS writes through config byte `0x40`, sizes the window from config byte `0x43`, and scans every 64 KiB; risk profile is old non-hotplug init logic plus chipset-specific assumptions about ROM window layout.
