# Research: sources/bpf-next/fs/gfs2/glops.h

Source group: `group-003588-c33c1f08bc69`
Grouped report: `Docs/researches/groups/group-003588-c33c1f08bc69_research.md`

## `sources/bpf-next/fs/gfs2/glops.h`
- Purpose: declaration header for glock-operation objects and a small public API for glops-related helpers.
- Important symbols: externs for each `gfs2_*_glops`, `gfs2_glops_list[]`, `gfs2_freeze_wq`, plus `gfs2_inode_metasync()` and `gfs2_ail_flush()`.
- Dependencies: depends on `incore.h` for `struct gfs2_glock_operations` and related types.
- Integration role: lets other GFS2 source files select the correct glock behavior tables or call common metadata/AIL flush helpers without depending on `glops.c` internals.
- Risks: low by itself; correctness depends on the consistency of exported operation objects with `LM_TYPE_*` values and glock core expectations.
- Study notes: use this with `incore.h`’s `struct gfs2_glock_operations` definition to map each callback slot to actual implementations in `glops.c`.
