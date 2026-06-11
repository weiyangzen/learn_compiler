# Research: sources/bpf-next/fs/gfs2/incore.h

Source group: `group-003588-c33c1f08bc69`
Grouped report: `Docs/researches/groups/group-003588-c33c1f08bc69_research.md`

## `sources/bpf-next/fs/gfs2/incore.h`
- Purpose: central in-memory type and flag definitions for GFS2. It describes glocks, holders, inodes, resource groups, quota state, transactions, journals, superblock state, lock-manager integration, and numerous state bits/constants.
- Important symbols: `struct gfs2_glock_operations`, `struct gfs2_holder`, `struct gfs2_glock`, `struct gfs2_inode`, `struct gfs2_rgrpd`, `struct gfs2_sbd`, `struct lm_lockname`, `struct lm_lockstruct`, `struct gfs2_alloc_parms`, plus flag enums `GLF_*`, `GIF_*`, `SDF_*`, `DFL_*`, and helpers like `GFS2_I`, `GFS2_SB`, `glock_sbd`, `gfs2_aspace`, `gfs2_glstats_inc`.
- Configuration and layout notes: `struct lm_lockname` is explicitly shaped to avoid interior holes because it is used as an rhashtable key. `struct gfs2_glock` packs state/target/demote/request/reply into bitfields guarded by `gl_lockref.lock`.
- Dependencies: includes broad kernel types (`fs`, `dlm`, `lockref`, workqueues, rhashtable, percpu, buffer heads) and exposes the shared ABI between glock, inode, log, quota, and rgrp code.
- Integration role: this is the structural backbone of the visible subsystem. Nearly every other provided file reads or mutates fields defined here.
- Risks: high coupling. Field ownership is partly implicit via comments rather than type system enforcement, so lock discipline matters. Several flags are cross-file protocols (`GIF_GLOP_PENDING`, `GLF_INSTANTIATE_NEEDED`, `GLF_TRY_TO_EVICT`, `SDF_WITHDRAWN`), and misuse could silently corrupt coherency or teardown paths.
- Study notes: learn this file before tracing control flow elsewhere. The comments on clone bitmaps, recovery flags, and key structure roles are more informative than many function bodies.
