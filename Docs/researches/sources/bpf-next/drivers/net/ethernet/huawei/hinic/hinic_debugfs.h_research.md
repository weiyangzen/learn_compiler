# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_debugfs.h

Source group: `group-002468-6934cd746404`
Grouped report: `Docs/researches/groups/group-002468-6934cd746404_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_debugfs.h`
- Header for the debugfs subsystem plus the packed line-table structures needed to query function configuration.
- Important symbols are `struct hinic_cmd_lt_rd`, `struct tag_sml_funcfg_tbl`, the table IDs/sizes, and debugfs helper prototypes.
- Dependencies are `hinic_dev.h` and the management command definitions used elsewhere.
- Risk is ABI drift: the bitfield layout in `tag_sml_funcfg_tbl` is firmware-defined and fragile if hardware format changes.
