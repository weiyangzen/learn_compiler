# Research: sources/bpf-next/drivers/md/persistent-data/dm-btree-internal.h

Source group: `group-002094-56294a2dd057`
Grouped report: `Docs/researches/groups/group-002094-56294a2dd057_research.md`

## `sources/bpf-next/drivers/md/persistent-data/dm-btree-internal.h`
- Purpose: internal layout and helper declarations for persistent btree implementation.
- Important symbols/configuration: `struct node_header`, `struct btree_node`, node flag bits, rolling spine structs (`ro_spine`, `shadow_spine`), accessor helpers (`key_ptr`, `value_ptr`, `value64`), `lower_bound()`, and `btree_get_overwrite_leaf()`.
- Dependencies: uses `dm-btree.h` types plus transaction-manager/block-manager internals.
- Integration role: shared private substrate for `dm-btree.c`, `dm-btree-spine.c`, and `dm-btree-remove.c`.
- Risks: on-disk structure packing/alignment is ABI-relevant; `node_header` must stay 8-byte aligned for 64-bit keys. `value_ptr()` arithmetic assumes validated metadata.
- Study notes: the “rolling locks” idea is central: at most two nodes are kept locked while traversing/shadowing, which shapes the insertion/removal algorithms.
