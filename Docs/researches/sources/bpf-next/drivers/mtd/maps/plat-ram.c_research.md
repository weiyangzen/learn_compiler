# Research: sources/bpf-next/drivers/mtd/maps/plat-ram.c

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/maps/plat-ram.c`
- Generic platform-device RAM map driver. It builds a `map_info` from a memory resource plus `struct platdata_mtd_ram`, probes either the configured map types or `map_ram`, and registers the result with optional partition parsing.
- Dependencies are platform resources, `simple_map_init()`, and the `platdata_mtd_ram` callback/partition ABI. Visible risk: after `mtd_device_parse_register()`, the code additionally calls `mtd_device_register()` when `pdata->nr_partitions` is nonzero, which looks inverted relative to the comment and risks duplicate registration semantics.
