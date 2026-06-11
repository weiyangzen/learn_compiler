# Research: sources/bpf-next/fs/ubifs/log.c

Source group: `group-003676-7843697aa273`
Grouped report: `Docs/researches/groups/group-003676-7843697aa273_research.md`

## `sources/bpf-next/fs/ubifs/log.c`
- Purpose: manages the UBIFS log, the fixed-area journal component that stores bud reference nodes and commit-start markers rather than file data.
- Important symbols/config: `empty_log_bytes()` computes remaining circular-log capacity; `c->min_log_bytes`, `c->max_bud_bytes`, `c->bg_bud_bytes`, `lhead_lnum/lhead_offs`, and `ltail_lnum` drive admission control and commit triggering.
- Core flow: `ubifs_add_bud_to_log()` writes a `UBIFS_REF_NODE` for a new bud, maps/unmaps log/target LEBs as needed, updates rolling log hash state, and inserts a `struct ubifs_bud` into the RB-tree plus journal-head bud list. Commit sequencing uses `ubifs_log_start_commit()`, `ubifs_log_end_commit()`, and `ubifs_log_post_commit()` to snapshot current heads, rotate the log tail, and only then release obsolete buds/log LEBs.
- Dependencies: wbuf/journal heads, UBI map/unmap/write helpers, authenticated hashing (`ubifs_shash_*`), master-node writing, and the buds RB-tree/list bookkeeping shared with recovery and replay.
- Integration role: the log is the indirection layer that makes buds discoverable after crashes and defines commit boundaries. Without accurate ref-node management, journal replay cannot reconstruct active bud ranges.
- Risks/study notes: correctness hinges on ordering: ref nodes must not point at unmapped/uninitialized buds, old buds cannot be released until commit fully completes, and log-space checks intentionally return `-EAGAIN` to force commit. `ubifs_consolidate_log()` is a recovery/repair path for a log crowded by failed commits and deduplicates bud refs conservatively.
