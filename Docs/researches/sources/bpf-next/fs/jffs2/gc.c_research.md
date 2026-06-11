# Research: sources/bpf-next/fs/jffs2/gc.c

Source group: `group-003597-4674ec960ab9`
Grouped report: `Docs/researches/groups/group-003597-4674ec960ab9_research.md`

## `sources/bpf-next/fs/jffs2/gc.c`
- Purpose: garbage collector core. Selects victim blocks, validates unchecked inodes before GC, moves live nodes, rewrites metadata/dirents/data/hole nodes, and hands empty blocks to erase.
- Important symbols/config: `jffs2_find_gc_block()`, `jffs2_garbage_collect_pass()`, `jffs2_garbage_collect_live()`, `jffs2_garbage_collect_pristine()`, plus specialized rewrite helpers for metadata, dirents, deletion dirents, holes, and data nodes.
- Dependencies: nearly every core subsystem: block lists/accounting, inocache state machine, read/write helpers, compression (`jffs2_compress()`), folio cache, xattr GC hooks, and erase scheduling.
- Integration role: central wear-recovery and space-reclamation engine that keeps append-only storage usable.
- Risks: highest-complexity file in this subset; many paths temporarily drop and reacquire locks; correctness depends on `REF_PRISTINE` vs `REF_NORMAL` semantics; deletion-dirent GC contains extra locking to inspect obsolete nodes safely; failed writes during pristine copy trigger retry logic with fresh allocation.
- Study notes: a useful mental model is three GC modes: copy pristine raw nodes intact, rewrite live inode-associated nodes semantically, or obsolete deletion nodes if they no longer mask older entries.
