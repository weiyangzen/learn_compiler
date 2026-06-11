# Research: sources/bpf-next/fs/ubifs/orphan.c

Source group: `group-003677-407f82441c48`
Grouped report: `Docs/researches/groups/group-003677-407f82441c48_research.md`

## `sources/bpf-next/fs/ubifs/orphan.c`
- Purpose: manages orphan inode tracking across crashes by maintaining an in-memory RB-tree/list set and persisting commit batches into the dedicated orphan area.
- Important symbols: `ubifs_add_orphan()` / `ubifs_delete_orphan()` update the live orphan set; `ubifs_orphan_start_commit()` freezes new orphans into a commit list; `write_orph_node()` / `write_orph_nodes()` serialize orphan batches; `consolidate()` rewrites the whole area when space is tight; `kill_orphans()` replays persisted orphan records during mount.
- Data flow: new orphans enter both an RB-tree and FIFO-style lists; commit writes `UBIFS_ORPH_NODE` records containing inode numbers and a commit number whose top bit marks the final node of that commit.
- Dependencies: orphan-area geometry fields (`orph_first`, `orph_last`, `ohead_lnum`, `ohead_offs`), flash write/unmap helpers, TNC lookup/removal, inode-node parsing, and `orphan_lock`.
- Integration role: closes the gap between unlink and final inode deletion, especially for open-but-unlinked files and unclean unmount recovery.
- Risks: correctness depends on max orphan count matching area capacity; consolidation rewrites the area atomically and must preserve ordering; deferred deletion via `orph_dnext` is required so commit-in-flight entries are not freed too early.
- Study notes: available orphan capacity is intentionally conservative (`tot_avail_orphs()` uses half the total area); mount-time recovery can treat later orphan nodes as out-of-date using commit-number ordering and the “last node” flag.
