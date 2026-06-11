# Research: sources/bpf-next/drivers/mtd/maps/sbc_gxx.c

Source group: `group-002333-da3e6454fa68`
Grouped report: `Docs/researches/groups/group-002333-da3e6454fa68_research.md`

## `sources/bpf-next/drivers/mtd/maps/sbc_gxx.c`
- Purpose: map driver for Arcom SBC-GXx boards with a 16 KiB flash window and page-select I/O ports; exposes one flash chip as three fixed partitions.
- Key symbols/config: `WINDOW_SHIFT/WINDOW_LENGTH/WINDOW_MASK`, `PAGE_IO`, and `DEVICE_ENABLE` describe the hardware window; `sbc_gxx_page()` pages the window; custom `read8`/`write8`/`copy_from`/`copy_to` methods lock `sbc_gxx_spin`; `partition_info[]` defines boot/data/app regions.
- Dependencies/integration/risk: depends on direct port I/O (`outw`) plus MTD `map_info` callbacks and `do_map_probe("cfi_probe")`; registers partitions directly with `mtd_device_register()`. Study note: all access is serialized around a global current-page cache (`page_in_window`), so correctness depends on that lock discipline; registration return values are not checked.
