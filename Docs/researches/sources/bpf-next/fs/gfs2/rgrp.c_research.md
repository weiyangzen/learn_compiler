# Research: sources/bpf-next/fs/gfs2/rgrp.c

Source group: `group-003590-c61a0bf704f9`
Grouped report: `Docs/researches/groups/group-003590-c61a0bf704f9_research.md`

## `sources/bpf-next/fs/gfs2/rgrp.c`
- Purpose: core GFS2 resource-group allocator and bitmap manager; loads the rindex, instantiates RG bitmaps/LVBs, tracks free/used/dinode/unlinked block states, manages per-inode reservations, performs block allocation/free, and issues FITRIM discards.
- Important symbols/config: `struct gfs2_rbm`, `struct gfs2_extent`, `gfs2_setbit()/gfs2_testbit()/gfs2_bitfit()`, `gfs2_rbm_find()`, `gfs2_blk2rgrpd()`, `compute_bitstructs()`, `gfs2_ri_update()/gfs2_rindex_update()`, `gfs2_rgrp_go_instantiate()`, reservation helpers (`rs_insert`, `gfs2_rs_deltree`, `gfs2_inplace_reserve/release`), allocation/free paths (`gfs2_alloc_blocks`, `__gfs2_free_blocks`, `gfs2_free_di`, `gfs2_unlink_di`), and discard path `gfs2_fitrim()`.
- Dependencies/integration/risk/study notes: tightly coupled to glocks, transactions, quota/statfs updates, metadata I/O, and tracepoints; correctness depends on lock layering (`sd_rindex_spin`, `rd_rsspin`, `rd_mutex`, glock state) plus clone-bitmap consistency and on-disk counters, with many failures escalating to `gfs2_consist_rgrpd()`/withdraw; best study path is rindex load -> RG instantiate/LVB sync -> reservation search -> allocation/free accounting.
