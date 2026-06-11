# Research: sources/bpf-next/fs/gfs2/glops.c

Source group: `group-003588-c33c1f08bc69`
Grouped report: `Docs/researches/groups/group-003588-c33c1f08bc69_research.md`

## `sources/bpf-next/fs/gfs2/glops.c`
- Purpose: glock-type-specific operations. It provides `gfs2_glock_operations` implementations for inode, rgrp, freeze, iopen, flock, nondisk, quota, and journal glocks, plus AIL flush helpers and inode/rgrp sync/invalidate routines.
- Important symbols: `gfs2_ail_flush`, `gfs2_ail_empty_gl`, `inode_go_sync`, `inode_go_inval`, `inode_go_instantiate`, `inode_go_held`, `rgrp_go_sync`, `rgrp_go_inval`, `freeze_go_callback`, `freeze_go_xmote_bh`, `iopen_go_callback`, and the exported `gfs2_*_glops` objects / `gfs2_glops_list[]`.
- Dependencies: consumes glock core callbacks from `glock.c`, address-space helpers, log/transaction code, rgrp helpers, inode refresh/parsing, security/ACL invalidation, journal header reading, and delete/eviction queueing.
- Integration role: this file is how generic glock state transitions become object-specific behavior. On demote/unlock it flushes metadata/data, drops page cache, invalidates ACL/security state, unmaps shared writable pages, coordinates freeze state, and schedules inode eviction/delete verification.
- Risks: sync/invalidate hooks run during lock state transitions, so any blocking, writeback, or cache invalidation mistake can break coherency across nodes. `inode_go_inval` and `inode_go_sync` are especially critical because they mix metadata mapping, data mapping, AIL state, and mmap interactions.
- Study notes: `gfs2_dinode_in()` is a key decoder for on-disk inode state into `struct gfs2_inode`; it validates type, height, exhash depth, stuffed size, and sets inode flags/aops. This is a good bridge between on-disk format and lock lifecycle.
