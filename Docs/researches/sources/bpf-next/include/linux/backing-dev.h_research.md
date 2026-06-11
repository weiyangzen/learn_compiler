# Research: sources/bpf-next/include/linux/backing-dev.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/backing-dev.h`
- Purpose: public helper/API header for `backing_dev_info` and `bdi_writeback`.
- Important symbols: lifecycle functions `bdi_alloc`, `bdi_init`, `bdi_register`, `bdi_unregister`, `bdi_put`; counter helpers `wb_stat_mod`, `wb_stat`, `wb_stat_sum`; capability bits `BDI_CAP_WRITEBACK` and `BDI_CAP_STRICTLIMIT`; cgroup-aware helpers such as `inode_cgwb_enabled`, `wb_find_current`, `wb_get_create_current`, `inode_to_wb`, and unlocked wb access transaction helpers.
- Dependencies: builds on `backing-dev-defs.h`, VFS (`fs.h`), scheduler/current task state, writeback structs, and cgroup APIs under `CONFIG_CGROUP_WRITEBACK`.
- Integration role: used by filesystem and writeback code to locate the correct wb, register BDIs, check writeback capability, and handle cgroup writeback association safely.
- Risks: the cgroup writeback helpers encode locking and RCU assumptions; `inode_to_wb()` explicitly warns under lockdep if called without one of the required locks. Callers that ignore the “must not be used by filesystems that support cgroup writeback” notes risk accounting bugs.
- Study notes: the most important conceptual split is default/root wb versus per-memcg wb. `unlocked_inode_to_wb_begin/end` is worth tracing because it shows how wb switching is synchronized without always taking inode locks.
