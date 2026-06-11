# Research: sources/bpf-next/fs/ubifs/lpt_commit.c

Source group: `group-003677-407f82441c48`
Grouped report: `Docs/researches/groups/group-003677-407f82441c48_research.md`

## `sources/bpf-next/fs/ubifs/lpt_commit.c`
- Purpose: handles LPT commit-time work: selecting dirty cnodes, laying them out, writing new LPT nodes, trivial and full LPT garbage collection, `lsave` population, and freeing obsolete COW copies.
- Important symbols: `get_cnodes_to_commit()` creates the circular commit list and marks nodes `COW_CNODE`; `layout_cnodes()` computes future on-flash positions and reserves `lsave`/`ltab`; `write_cnodes()` emits the serialized nodes; `lpt_gc()` / `lpt_gc_lnum()` reclaim big-LPT space by marking old nodes dirty; `ubifs_lpt_start_commit()`, `ubifs_lpt_end_commit()`, and `ubifs_lpt_post_commit()` define the lifecycle.
- Dependencies: reuses packing helpers from `lpt.c`, depends on `lp_mutex`, `ltab` bookkeeping, `ubifs_leb_unmap()/write()/read()`, dirty-flag bits, and authenticated LPT hashing (`ubifs_lpt_calc_hash()`).
- Integration role: this is the persistence engine for LPT mutations. It turns dirty in-memory metadata into a new wandering-tree version and keeps enough free LPT space available for future commits.
- Risks: `layout_cnodes()` and `write_cnodes()` must stay behaviorally identical, including `lsave`/`ltab` placement and LEB allocation order; memory barriers around clearing `DIRTY_CNODE`/`COW_CNODE` are correctness-critical; big-LPT GC works by scanning raw on-flash nodes, so type/length parsing must exactly match serialization.
- Study notes: small LPT can fall back to “write everything dirty”; big LPT prefers targeted GC and persisted `lsave`; `populate_lsave()` prioritizes empty/freeable/index-dirty candidates to reduce immediate post-mount scanning.
