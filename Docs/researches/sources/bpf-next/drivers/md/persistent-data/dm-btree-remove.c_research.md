# Research: sources/bpf-next/drivers/md/persistent-data/dm-btree-remove.c

Source group: `group-002094-56294a2dd057`
Grouped report: `Docs/researches/groups/group-002094-56294a2dd057_research.md`

## `sources/bpf-next/drivers/md/persistent-data/dm-btree-remove.c`
- Purpose: removal/rebalancing algorithms for immutable B+ trees under the rolling-lock/shadowing constraints.
- Important symbols/configuration: sibling rebalance helpers (`rebalance2`, `rebalance3`), merge/delete helpers, `remove_raw()`, `dm_btree_remove()`, and `dm_btree_remove_leaves()`.
- Dependencies: depends heavily on spine helpers, `dm_tm_shadow_block()`, child refcount management (`inc_children`), and btree node layout helpers.
- Integration role: provides mutation counterpart to insertion/lookup while preserving copy-on-write and minimum occupancy constraints.
- Risks: logic is complex and correctness-sensitive. Parent pointers are manually patched after shadowing children. Functions assume tree invariants established by validators and insertion code; corruption can lead to `-EILSEQ`/`-EINVAL`.
- Study notes: read the top comment first; it explains the deletion strategy better than the code. `remove_leaves()` repeatedly removes contiguous bottom-level keys without pruning empty upper subtrees.
