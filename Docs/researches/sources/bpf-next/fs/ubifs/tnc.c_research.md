# Research: sources/bpf-next/fs/ubifs/tnc.c

Source group: `group-003678-3fa425341aa4`
Grouped report: `Docs/researches/groups/group-003678-3fa425341aa4_research.md`

## `sources/bpf-next/fs/ubifs/tnc.c`
- Purpose: core TNC implementation for lookup, insertion, replacement, deletion, collision handling, leaf-node caching, bulk-read preparation, and replay-safe handling of dangling branches.
- Key symbols/config: old-index RB-tree helpers (`insert_old_idx*`, `destroy_old_idx()`), copy-on-write dirtiness (`dirty_cow_znode()`, `dirty_cow_bottom_up()`), tree search (`ubifs_lookup_level0()`, `lookup_level0_dirty()`), collision resolution (`resolve_collision*`, `fallible_resolve_collision()`), mutation APIs (`ubifs_tnc_add*`, `ubifs_tnc_replace()`, `ubifs_tnc_remove*`, `ubifs_tnc_remove_range()`), read paths (`ubifs_tnc_locate()`, `ubifs_tnc_bulk_read()`).
- Dependencies/integration: central to inode/data/dentry lookups, journal replay, GC relocation, and commit; depends on `tnc_mutex`, znode clean/dirty counters, key comparison helpers, hash verification, write-buffer aware reads, and GC sequencing (`gc_seq`, `gced_lnum`).
- Risks: hashed-key collisions are subtle and can require left/right scans across sibling znodes; replay mode tolerates missing on-media leaves via “fallible” helpers; GC races are handled by dropping the mutex, reading fallibly, then retrying safely if `maybe_leb_gced()` says the LEB may have moved.
- Study notes: leaf-node cache (`zbr->leaf`) only applies to hashed leaves like dent/xent nodes; `old_idx` exists to preserve a recoverable pre-commit index image; the long comment in `ubifs_lookup_level0()` explains why equivalent hashed keys may sit in surprising branches.
