# Research: sources/bpf-next/include/linux/of_fdt.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/of_fdt.h`
- Flattened Device Tree boot-time and unflattening interface. It covers scanning raw FDT blobs early, exporting initial boot DT pointers, and converting flat data into live `device_node` trees.
- Important symbols/config: `OF_DT_HEADER`, `of_fdt_unflatten_tree()`, `initial_boot_params`, `__dtb_start/__dtb_end`, `of_scan_flat_dt()`, `of_get_flat_dt_prop()`, `early_init_dt_scan_*()`, and `unflatten_device_tree()`. `CONFIG_OF_FLATTREE` and `CONFIG_OF_EARLY_FLATTREE` split “arbitrary FDT handling” from “early boot scanning”.
- Dependencies/integration: used during architecture boot before the full OF tree exists; later hands off to the normal `of.h` world.
- Risks/study notes: many APIs are boot-only in intent (`__initdata`, early scan hooks). The header exposes raw-node handles as `unsigned long` and raw big-endian cell parsing, so consumer code needs exact FDT calling conventions.
