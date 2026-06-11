# Research: sources/bpf-next/fs/resctrl/rdtgroup.c

Source group: `group-003656-d8287806d88c`
Grouped report: `Docs/researches/groups/group-003656-d8287806d88c_research.md`

## `sources/bpf-next/fs/resctrl/rdtgroup.c`
- Purpose: core resctrl filesystem implementation: mount/unmount, group creation/removal/rename, file registration, CPU/task assignment, default allocation setup, monitor-directory creation, and domain online/offline handling.
- Important symbols: global state (`rdtgroup_mutex`, `rdt_all_groups`, `resctrl_schema_all`, `resctrl_mounted`); CLOSID allocator (`closid_init/alloc/free`); kernfs bridge (`rdtgroup_kn_lock_live()`, `rdtgroup_add_files()`, `rdtgroup_mkdir/rmdir/rename()`); task/CPU migration (`rdtgroup_tasks_write()`, `rdtgroup_cpus_write()`, `update_closid_rmid()`); mount path (`rdt_get_tree()`) and teardown (`rdt_kill_sb()`, `resctrl_exit()`).
- Dependencies/config: extensive use of kernfs, fs_context, resctrl arch hooks, monitor helpers from `monitor.c`, and pseudo-lock hooks. Feature visibility is driven by `rftype.fflags`, runtime arch capability checks, and mount options (`cdp`, `cdpl2`, `mba_MBps`, `debug`).
- Integration role: orchestrator of the whole subsystem. Other files mostly implement operations that this file wires into kernfs and lifecycle events.
- Risks: high concurrency complexity around kernfs active refs, CPU hotplug, and global mutexing; teardown must coordinate task moves, CLOSID/RMID recycling, and delayed work; file visibility is mutable at runtime; group rename for MON groups changes parent CLOSID relationships.
- Study notes: start here for system structure. Follow `res_common_files[]` to map userspace files to handlers, then `rdt_get_tree()` for mount setup, then `rdtgroup_mkdir_*()` and `rdtgroup_rmdir_*()` for lifecycle.
