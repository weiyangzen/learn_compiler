# Research: sources/bpf-next/lib/btree.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/btree.c`
- Purpose: simple in-memory B+Tree keyed by fixed-length `unsigned long` arrays and storing non-NULL pointers.
- Important symbols: geometry descriptors `btree_geo32/64/128`; lifecycle `btree_init`, `btree_destroy`; CRUD `btree_lookup`, `btree_insert`, `btree_update`, `btree_remove`, `btree_merge`; traversal `btree_visitor`, `btree_grim_visitor`.
- Dependencies/config: uses a slab cache plus per-tree mempool; key geometry drives node layout (`no_pairs`, `keylen`, `no_longs`).
- Integration role: sparse-key map alternative to radix-tree-like structures, optimized for node-local work vs pointer fanout.
- Risks: not concurrency-safe by itself; heavy use of `BUG_ON`; deletion rebalance is intentionally simple and relaxes classic B+Tree fullness invariants.
- Study notes: node layout is unusual: lowest values are on the right conceptually, but used slots fill from the left and empty pairs are zeroed. Read `find_level()`, split in `btree_insert_level()`, and merge/rebalance on delete.
