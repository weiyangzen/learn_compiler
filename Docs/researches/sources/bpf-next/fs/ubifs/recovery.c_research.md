# Research: sources/bpf-next/fs/ubifs/recovery.c

Source group: `group-003677-407f82441c48`
Grouped report: `Docs/researches/groups/group-003677-407f82441c48_research.md`

## `sources/bpf-next/fs/ubifs/recovery.c`
- Purpose: implements crash recovery for master nodes, journal/log LEBs, partially written heads, deferred cleanups from RO mounts, GC-head recovery, and inode-size fixups inferred from journal replay.
- Important symbols: `ubifs_recover_master_node()` reconstructs the usable master copy under a one-corruption-window assumption; `ubifs_recover_leb()` and `ubifs_recover_log_leb()` rescan damaged LEBs and trim/pad corruption consistent with power-cut semantics; `ubifs_recover_inl_heads()` cleans index/LPT heads; `ubifs_clean_lebs()` replays deferred writes; `ubifs_rcvry_gc_commit()` re-establishes a GC LEB and forces a commit; `ubifs_recover_size_accum()` / `ubifs_recover_size()` repair inode-size mismatches.
- Recovery model: assumes UBIFS writes only to erased `0xFF` space, in forward order, and corruption from power loss can affect only the final write unit; anything violating that model is treated as non-recoverable corruption.
- Dependencies: scan infrastructure, node validation, LEB read/change/unmap APIs, TNC lookup/remove/update, journal commit/GC paths, VFS inodes, and size-tracking RB-tree state in `ubifs_info`.
- Integration role: this file is the mount-time “damage containment” layer that converts an unclean shutdown into either a sanitized on-flash state or a hard failure.
- Risks: the power-cut heuristics are strict and alignment-sensitive (`max_write_size`, `min_io_size`); RO mount recovery defers writes and must later flush `rcvrd_mst_node` and `unclean_leb_list`; in-place inode-size repair rewrites whole LEB contents and depends on correct CRC regeneration.
- Study notes: GC-head recovery is subtle because commit ordering and free-LEB selection interact; size recovery tracks per-inode `i_size` versus maximum data/truncation extent to remove orphaned data or grow inode size.
