# Research: sources/bpf-next/fs/orangefs/orangefs-mod.c

Source group: `group-003649-610d90bcd9af`
Grouped report: `Docs/researches/groups/group-003649-610d90bcd9af_research.md`

## `sources/bpf-next/fs/orangefs/orangefs-mod.c`
- Purpose: module init/exit and top-level OrangeFS subsystem wiring.
- Important symbols: `orangefs_init()`, `orangefs_exit()`, `purge_inprogress_ops()`, globals such as `orangefs_stats`, `hash_table_size`, timeout tunables, `orangefs_request_mutex`, request list/hash table storage, and `orangefs_fs_type`.
- Dependencies: op/inode caches, fsid key table, debugfs/sysfs, device request transport, filesystem registration.
- Integration role: bootstraps the module, allocates the in-progress op hash table, exposes module parameters, and tears everything down in reverse order.
- Risks: startup/teardown ordering matters because multiple subsystems share global state; `purge_inprogress_ops()` marks ops purged under the hash-table lock and relies on downstream completion handling to unwind safely.
- Study notes: the OrangeFS filesystem name is `"pvfs2"` at mount time even though the module is named OrangeFS.
