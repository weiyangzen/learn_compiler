# Research: sources/bpf-next/drivers/mtd/maps/map_funcs.c

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/maps/map_funcs.c`
- Out-of-line implementations of `simple_map_init()` hooks when complex mappings are enabled. It just wraps `inline_map_read/write/copy_from/copy_to` in callable functions and installs them into `map_info`.
- Integration role is ABI/build support: drivers calling `simple_map_init()` get function pointers instead of relying solely on inlines. The only functional guard is `BUG_ON(!map_bankwidth_supported(map->bankwidth))`.
