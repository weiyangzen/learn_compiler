# Research: sources/bpf-next/fs/gfs2/rgrp.h

Source group: `group-003590-c61a0bf704f9`
Grouped report: `Docs/researches/groups/group-003590-c61a0bf704f9_research.md`

## `sources/bpf-next/fs/gfs2/rgrp.h`
- Purpose: public RG allocator header exposing reservation/allocation/free/discard APIs and lightweight RG helpers.
- Important symbols/config: reservation sizing constants `RGRP_RSRV_MINBLKS` and `RGRP_RSRV_ADDBLKS`, `GFS2_AF_ORLOV`, `struct gfs2_rgrp_list`, and inline state helpers `gfs2_rs_active()` and `rgrp_contains_block()`.
- Dependencies/integration/risk/study notes: consumed broadly by allocator, xattr, and superblock code; most exported functions require callers to already understand glock/transaction preconditions, so this header is the map of allocator entry points rather than a standalone policy description.
