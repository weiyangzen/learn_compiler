# Research: sources/bpf-next/fs/xfs/scrub/bmap_repair.c

Source group: `group-003693-60bb3fdb445b`
Grouped report: `Docs/researches/groups/group-003693-60bb3fdb445b_research.md`

## `sources/bpf-next/fs/xfs/scrub/bmap_repair.c`

Purpose: Repairs inode data/attr fork block mappings by reconstructing mappings from rmaps, building a new extents/btree fork, updating inode counters/flags, and reaping old bmbt blocks.

Important symbols/configuration:
- `struct xrep_bmap` holds staged old bmbt blocks, new fork builder, recovered bmap records, block counts, fork type, reflink decision state, and unwritten policy.
- `xrep_bmap_find_mappings` scans all rtgroups and AGs, harvesting relevant rmaps into `bmap_records` and old bmbt block bitmaps; `xrep_bmap_find_delalloc` preserves in-core delalloc reservations.
- `xrep_bmap_from_rmap` converts rmaps into one or more `xfs_bmbt_rec` entries, splitting at `XFS_MAX_BMBT_EXTLEN`.
- `xrep_bmap_build_new_fork` sorts mappings, initializes staged inode fork, chooses extents vs btree format, bulk-loads if needed, commits staged root, and resets inode counters.
- `xrep_bmap_reset_counters` updates `i_nblocks`, optional reflink flag, and dquot block counts based on new vs old bmbt block usage.
- Entry points: `xrep_bmap_data`, `xrep_bmap_attr`.

Dependencies/integration:
- Requires `rmapbt`; for rt data also leverages `rtrmapbt`.
- Uses `xfsb_bitmap`, `xfarray`, `xrep_newbt`, quota updates, staged btree helpers, and reap helpers.
- Depends on caller having appropriate inode locking/transaction context; it explicitly joins `sc->ip` to the transaction before commit.

Risks:
- Repair infers mapping truth from rmaps; if rmaps are wrong, rebuilt file mappings will also be wrong.
- Reflink handling is conditional and fork-specific; `RLS_UNKNOWN` triggers refcount scans to decide whether the inode reflink flag must be set.
- Attr fork repair through this file only handles extent/btree forks; local-format attr repair is delegated elsewhere.

Study notes:
- This file mirrors the generic repair pattern seen in other modules: scan authoritative metadata, stage new structure, atomically install it, then reap old blocks.
- Watch how it separates “real mappings” from delalloc placeholders so that on-disk rebuild and in-core fork reconstruction stay consistent.
