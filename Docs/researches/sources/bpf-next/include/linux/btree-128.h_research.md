# Research: sources/bpf-next/include/linux/btree-128.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/btree-128.h`
Purpose: typed wrapper layer exposing the generic kernel B-tree API for 128-bit keys represented as two `u64`s. Important symbols are `struct btree_head128`, wrappers like `btree_lookup128()`, `btree_insert128()`, `btree_last128()`, merge/visitor helpers, and `btree_for_each_safe128`. It depends on the generic B-tree implementation (`btree_head`, `btree_geo128`, visitor callbacks) and integrates as a convenience API to avoid manual key packing. Risk/study note: keys are passed by casting `u64[2]` to `unsigned long *`, so portability relies on the underlying generic geometry expecting that exact representation.
