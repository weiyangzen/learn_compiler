# Research: sources/bpf-next/drivers/md/persistent-data/dm-btree.c

Source group: `group-002094-56294a2dd057`
Grouped report: `Docs/researches/groups/group-002094-56294a2dd057_research.md`

## `sources/bpf-next/drivers/md/persistent-data/dm-btree.c`
- Purpose: main persistent B+ tree implementation for lookup, insertion/overwrite, deletion of entire trees, key finding, walking, and cursor iteration.
- Important symbols/configuration: on-disk value annotations (`__dm_bless_for_disk` flow), `dm_btree_empty/del/lookup/lookup_next/insert/insert_notify/find_* /walk/cursor_*`, and node split/rebalance helpers.
- Dependencies: block manager, transaction manager, space map, spine internals, and value-type callbacks for leaf semantics.
- Integration role: core indexed metadata structure reused by arrays, space maps, and overflow refcount trees.
- Risks: only single-level trees support `walk()` and overwrite-leaf optimization. Insert path has many copy-on-write corner cases: root split beneath, sibling rebalance, and overwrite vs true insert. `dm_btree_del()` uses an explicit heap stack with depth limit `MAX_SPINE_DEPTH`.
- Study notes: distinguish “levels” in `dm_btree_info` from tree depth; multi-level here means nested trees, not just internal-node height. `dm_btree_lookup_next()` is the sparse-scan helper used to find the next existing leaf key.
