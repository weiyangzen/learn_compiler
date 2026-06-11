# Research: sources/bpf-next/drivers/md/bcache/extents.c

Source group: `group-002074-5ca776459a95`
Grouped report: `Docs/researches/groups/group-002074-5ca776459a95_research.md`

## `sources/bpf-next/drivers/md/bcache/extents.c`
Purpose: key semantics layer for both interior btree pointers and leaf data extents: validation, pretty-printing, sort/merge rules, and insert fixups for overlapping extents.
Important symbols/configuration: `bch_btree_keys_ops` and `bch_extent_keys_ops`; `__bch_btree_ptr_invalid()`, `__bch_extent_invalid()`, `bch_extent_insert_fixup()`, `bch_extent_merge()`, `bch_extent_sort_fixup()`.
Dependencies/integration: plugged into `bch_btree_keys_init()` from `btree.c`; relies on bucket/gen/GC state from `cache_set`; dirty-sector accounting calls `bcache_dev_sectors_dirty_add()`.
Risks: correctness depends on precise overlap surgery during insert and sort fixup; replace operations validate that found extents still match the original replacement key; “expensive” pointer checks opportunistically lock `bucket_lock`, so invariant checking is partial.
Study notes: btree pointer ops and extent ops share the same generic bset engine but enforce different invariants; for leaves, the hardest logic is overlap splitting/trimming plus dirty accounting updates.
