# Research: sources/bpf-next/fs/ubifs/gc.c

Source group: `group-003676-7843697aa273`
Grouped report: `Docs/researches/groups/group-003676-7843697aa273_research.md`

## `sources/bpf-next/fs/ubifs/gc.c`
- Purpose: implements UBIFS garbage collection for both data LEBs and index LEBs. Data GC copies still-live nodes into the GC journal head and frees/unmaps the source LEB; index GC instead marks index nodes dirty in TNC and defers reuse until commit.
- Important symbols/config: `SOFT_LEBS_LIMIT` and `HARD_LEBS_LIMIT` bound multi-LEB GC retries; comments define `dead_wm` and `dark_wm` as key policy thresholds for whether a LEB is worth collecting or safely reclaimable.
- Core flow: `ubifs_garbage_collect()` finds candidate dirty LEBs via lprops, calls `ubifs_garbage_collect_leb()`, and either returns a freed LEB, asks caller to commit with `-EAGAIN`, or gives up with `-ENOSPC`. `move_nodes()` sorts live nodes, preserves data-node order for bulk read locality, moves them through `ubifs_wbuf_write_nolock()`, and updates TNC with `ubifs_tnc_replace()`.
- Dependencies: tightly coupled to journal heads (`GCHD`), lprops accounting (`ubifs_change_one_lp`, `ubifs_find_dirty_leb`, `ubifs_return_leb`), TNC lookups/replacements, scanning (`ubifs_scan`), and authenticated mode helpers (`ubifs_shash_update`, `ubifs_prepare_auth_node`).
- Integration role: this is the allocator’s pressure-relief path used when the journal cannot find space. It also coordinates with commit via `c->idx_gc`, `ubifs_gc_start_commit()`, and `ubifs_gc_end_commit()` to safely retire index LEBs after recovery requirements are satisfied.
- Risks/study notes: correctness depends on syncing non-GC write buffers before unmapping, because buffered writes may obsolete nodes in the soon-to-be-erased LEB. There are subtle race markers (`c->gced_lnum`, `c->gc_seq`, memory barriers) for TNC visibility. Progress is heuristic rather than guaranteed; repeated `-EAGAIN` is explicitly possible near-full or misconfigured filesystems.
