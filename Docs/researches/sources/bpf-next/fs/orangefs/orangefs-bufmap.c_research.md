# Research: sources/bpf-next/fs/orangefs/orangefs-bufmap.c

Source group: `group-003649-610d90bcd9af`
Grouped report: `Docs/researches/groups/group-003649-610d90bcd9af_research.md`

## `sources/bpf-next/fs/orangefs/orangefs-bufmap.c`
- Purpose: shared-memory buffer map manager used for OrangeFS bulk I/O and readdir slot allocation, including user-page pinning, folio grouping, slot accounting, and iterator copy routines.
- Important symbols: slot-map helpers `install()/get()/put()/run_down()`, `orangefs_bufmap_initialize()`, `orangefs_bufmap_finalize()`, `orangefs_bufmap_run_down()`, `orangefs_bufmap_copy_from_iovec()`, `orangefs_bufmap_copy_to_iovec()`.
- Dependencies: userspace-provided `ORANGEFS_dev_map_desc`, page pinning (`pin_user_pages_fast`), folio APIs, wait queues/timeouts, and global transport lifecycle from `devorangefs-req.c`.
- Integration role: establishes the kernel view of the daemon’s shared memory region, then hands out descriptor indices for file I/O and readdir operations.
- Risks: lifetime/state transitions are tricky. `mark_killed()` and `run_down()` coordinate teardown using signed counter states; copy helpers assume `__orangefs_bufmap` remains valid while active; descriptor-to-folio layout must match the mapped user pages exactly.
- Study notes: optimized fast path handles the common “two 2 MiB folios per 4 MiB descriptor” case. Otherwise each descriptor stores an array of folio pointers plus per-folio offsets.
