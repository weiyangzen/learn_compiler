# Research: sources/bpf-next/fs/gfs2/main.c

Source group: `group-003589-3acc6f8ede9d`
Grouped report: `Docs/researches/groups/group-003589-3acc6f8ede9d_research.md`

## `sources/bpf-next/fs/gfs2/main.c`
- Purpose: Module-level init/exit for the GFS2 filesystem and global allocator/workqueue setup.
- Important symbols/configuration: slab constructors `gfs2_init_inode_once`, `gfs2_init_glock_once`, `gfs2_init_gl_aspace_once`; module init/exit `init_gfs2_fs`, `exit_gfs2_fs`; global workqueues `gfs2_recovery_wq`, `gfs2_control_wq`, `gfs2_freeze_wq`; mempool `gfs2_page_pool`.
- Dependencies: glock/quota/recovery/debugfs/sysfs init helpers, VFS `register_filesystem`, slab and workqueue infrastructure.
- Integration role: Bootstraps all shared caches and workers used by mount-time and runtime GFS2 components. `gfs2_control_wq` is especially relevant for DLM recovery coordination in `lock_dlm.c`.
- Risks: Initialization and unwind are long and manual; failure ordering must match object dependencies exactly. Global resources mean bugs here affect all mounted instances, not a single superblock.
- Study notes: This file is mostly lifecycle plumbing; it is useful for locating global caches and workqueues referenced elsewhere.
