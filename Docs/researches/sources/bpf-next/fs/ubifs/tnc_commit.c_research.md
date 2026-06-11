# Research: sources/bpf-next/fs/ubifs/tnc_commit.c

Source group: `group-003678-3fa425341aa4`
Grouped report: `Docs/researches/groups/group-003678-3fa425341aa4_research.md`

## `sources/bpf-next/fs/ubifs/tnc_commit.c`
- Purpose: commit-time TNC machinery that snapshots dirty znodes, assigns on-flash locations, optionally reuses gaps in dirty index LEBs, writes new index nodes, and finalizes znode state.
- Key symbols/config: `get_znodes_to_commit()`, `alloc_idx_lebs()`, `layout_commit()`, `layout_in_gaps()`, `layout_in_empty_space()`, `make_idx_node()`, `write_index()`, `free_obsolete_znodes()`, `ubifs_tnc_start_commit()`, `ubifs_tnc_end_commit()`.
- Dependencies/integration: consumes dirty znodes marked with `COW_ZNODE`, updates `c->zroot` and parent branch hashes, manipulates lprops/index-head state, uses generic LEB scan results for gap filling, and updates budgeting fields like `bi.old_idx_sz`.
- Risks: out-of-space falls back to in-gap commit, which rewrites whole index LEBs atomically and depends on correctly identifying obsolete index nodes; write-time consistency checks verify planned `(lnum, offs, len)` matches actual znode placement; counters are intentionally updated in stages, so transient states are expected during commit.
- Study notes: start/end commit are split phases: `ubifs_tnc_start_commit()` reserves/layouts and freezes dirty znodes into the commit ring via `cnext`, while `ubifs_tnc_end_commit()` writes and then converts surviving znodes back to clean cache entries.
