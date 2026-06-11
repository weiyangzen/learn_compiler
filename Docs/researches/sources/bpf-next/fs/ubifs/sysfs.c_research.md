# Research: sources/bpf-next/fs/ubifs/sysfs.c

Source group: `group-003678-3fa425341aa4`
Grouped report: `Docs/researches/groups/group-003678-3fa425341aa4_research.md`

## `sources/bpf-next/fs/ubifs/sysfs.c`
- Purpose: exposes per-mount UBIFS error counters in sysfs and manages the UBIFS kset under `fs_kobj`.
- Key symbols/config: `struct ubifs_attr`, `UBIFS_ATTR*` macros, attributes `errors_magic`, `errors_node`, `errors_crc`, `ubifs_attr_show()`, `ubifs_sysfs_register()`, `ubifs_sysfs_unregister()`, global `ubifs_kset`.
- Dependencies/integration: allocates `c->stats`, publishes a kobject named from `UBIFS_DFS_DIR_NAME` plus `ubi_num/vol_id`, and is called from mount/unmount plus module init/exit.
- Risks: kobject lifetime is explicit and uses `completion` in `ubifs_sb_release()` to wait for teardown; register failure must free both stats and kobject state; attribute values depend on `c->stats` existing for the mount lifetime.
- Study notes: this file is intentionally narrow; it does not update counters, only exposes them.
