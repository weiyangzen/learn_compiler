# Research: sources/bpf-next/fs/jfs/jfs_metapage.c

Source group: `group-003601-cc06c8268c6f`
Grouped report: `Docs/researches/groups/group-003601-cc06c8268c6f_research.md`

## `sources/bpf-next/fs/jfs/jfs_metapage.c`
- Purpose: metadata page cache layer on top of folios/pages, with JFS-specific objects (`struct metapage`), read/write I/O, journaling interaction, release/invalidate logic, and migration support.
- Important symbols/configuration: metapage locking helpers (`trylock_metapage`, `lock_metapage`, `unlock_metapage`); pooled allocation via `metapage_cache` and `metapage_mempool`; `meta_anchor` for multiple metapages per folio when `MPS_PER_PAGE > 1`; address-space ops `jfs_metapage_aops`.
- Dependencies/integration: maps logical blocks through `xtLookup`; uses `jfs_log` sync list via `remove_from_logsync()` and `mp->lsn/log/clsn`; writeback path respects `mp->nohomeok` and may trigger `jfs_flush_journal()` when metadata cannot go home yet; mount code assigns this aops to metadata inodes.
- Risks/study notes: correctness depends on coordination between folio lock, metapage lock bit, and journal state bits (`META_dirty`, `META_io`, `META_discard`); `release_metapage()` and endio paths both manipulate sync-list membership; migration code must update `mp->data` pointers after folio moves.
