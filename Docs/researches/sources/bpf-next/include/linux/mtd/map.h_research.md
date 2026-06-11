# Research: sources/bpf-next/include/linux/mtd/map.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/map.h`
- Purpose: core abstraction for memory-mapped flash buses, especially NOR/map drivers.
- Key symbols: config-driven bank-width macros, `map_word` union, `struct map_info`, `struct mtd_chip_driver`, probe/destroy APIs, `inline_map_*()` accessors, `map_word_*()` helpers.
- Dependencies/integration: sits between board mapping drivers and chip drivers; chip probes operate through `map_read/map_write/map_copy_*` instead of raw MMIO. Risk/study notes: compile-time `CONFIG_MTD_MAP_BANK_WIDTH_*` changes ABI/behavior heavily, large bank widths fall back to memcpy-based indirect handling, and `simple_map_init()` only validates widths when complex mappings are disabled.
