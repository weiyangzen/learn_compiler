# Research: sources/bpf-next/fs/zonefs/sysfs.c

Source group: `group-003709-5b9a51bf9b2c`
Grouped report: `Docs/researches/groups/group-003709-5b9a51bf9b2c_research.md`

## `sources/bpf-next/fs/zonefs/sysfs.c`
- Purpose: per-mount sysfs exposure of zonefs runtime counters.
- Important symbols: custom attr wrapper `struct zonefs_sysfs_attr`, read-only attributes `max_wro_seq_files`, `nr_wro_seq_files`, `max_active_seq_files`, `nr_active_seq_files`, registration helpers `zonefs_sysfs_register` / `_unregister`, global root init/exit.
- Dependencies/config: depends on kobject/sysfs APIs and `struct zonefs_sb_info`.
- Integration role: publishes open/active sequential-zone limits and current counts under a `zonefs` sysfs hierarchy for mounted instances.
- Risks: registration teardown uses completion + custom release callback; callers must unregister before freeing `sbi`.
- Study notes: matches counters maintained in `super.c` and `file.c`.
