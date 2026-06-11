# Research: sources/bpf-next/fs/gfs2/bmap.c

Source group: `group-003587-5c58269d2986`
Grouped report: `Docs/researches/groups/group-003587-5c58269d2986_research.md`

## `sources/bpf-next/fs/gfs2/bmap.c`
- Purpose: implements GFS2 block mapping, iomap integration, allocation, stuffed-file unstuffing, hole punching, truncation, extent queries, and journal extent caching.
- Important symbols/config: `struct metapath`, `gfs2_iomap_ops`, `gfs2_iomap_write_ops`, `gfs2_writeback_ops`, `gfs2_block_map`, `gfs2_iomap_{get,alloc}`, `__gfs2_iomap_get`, `__gfs2_iomap_alloc`, `gfs2_unstuff_dinode`, `punch_hole`, `gfs2_setattr_size`, `gfs2_map_journal_extents`; private flag `IOMAP_F_GFS2_BOUNDARY`.
- Dependencies/integration: central bridge between GFS2 metadata trees and Linux iomap/writeback. It depends on glocks, transactions, quota, rgrp reservation/allocation, pagecache truncation, and directory/journal helpers.
- Risks: this is the highest-risk file in the subset. Tree-height growth, partial allocation rollback, transaction splitting during truncation, and multi-rgrp deallocation are all complex. Error paths explicitly punch newly allocated holes back out and rewrite dinodes at transaction boundaries to preserve crash consistency.
- Study notes: metapath walking is the core abstraction. Stuffed files are a separate inline-data regime; many write paths first decide whether to unstuff. Hole punching works bottom-up and right-to-left to preserve on-disk recoverability.
