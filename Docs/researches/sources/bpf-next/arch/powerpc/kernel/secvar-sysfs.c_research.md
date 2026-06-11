# Research: sources/bpf-next/arch/powerpc/kernel/secvar-sysfs.c

Source group: `group-000824-bfc53f0098eb`
Grouped report: `Docs/researches/groups/group-000824-bfc53f0098eb_research.md`

## `sources/bpf-next/arch/powerpc/kernel/secvar-sysfs.c`
- Purpose: exports secure variables under `/sys/firmware/secvar` with format metadata, per-variable size/data views, and update write paths.
- Important symbols: top-level `format_show()` and per-variable `size_show()`, `data_read()`, `update_write()`; `add_var()` instantiates one kobject per variable; `secvar_sysfs_load()` enumerates dynamically via `get_next()`, otherwise `secvar_sysfs_load_static()` uses `var_names`; `secvar_sysfs_init()` builds the hierarchy.
- Dependencies: `secvar_ops` backend methods (`format`, `get`, `set`, `max_size`, optional `get_next`/`var_names`), kobjects/ksets/sysfs, and `plpks_config_create_softlink()`.
- Integration role: user-facing secure-boot variable management frontend; decouples backend storage format from sysfs exposure.
- Risks: sysfs write buffers are capped by `PAGE_SIZE`, and the code only warns if backend `max_size` exceeds that; data reads allocate the whole variable size per request; initialization fails hard if backend ops are missing or inconsistent.
- Study notes: the sysfs shape is fixed by attribute groups: each variable kobject gets `size`, binary `data`, and binary `update`; `/sys/firmware/secvar/config` softlink is already flagged deprecated in logs.
