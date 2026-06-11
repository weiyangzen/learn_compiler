# Research: sources/bpf-next/drivers/mtd/maps/physmap-core.c

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/maps/physmap-core.c`
- Central generic “physmap” driver for memory-mapped flash/RAM/ROM. Key responsibilities are OF vs platform-data initialization (`physmap_flash_of_init()`/`physmap_flash_pdata_init()`), optional GPIO-extended addressing, optional per-platform map overrides, probing via `do_map_probe()`, multi-map concatenation, and partition parsing/registration.
- Dependencies are broad: platform resources, OF bindings, `physmap-*.c` helpers, runtime PM, `mtd_concat`, and optional addr GPIOs. Study notes: this is the main integration hub for map drivers; visible risk is that `map.size` is derived as a power-of-two window (`BIT(win_order + gpio_bits)`) rather than directly using `resource_size(res)`, which can overstate coverage when the resource size is not an exact power of two.
