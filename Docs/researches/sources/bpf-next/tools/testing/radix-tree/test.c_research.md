# Research: sources/bpf-next/tools/testing/radix-tree/test.c

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/radix-tree/test.c`
Purpose: shared helper implementation for radix-tree/xarray tests, including item lifecycle, tag wrappers, gang-scan utilities, tag-copying, internal consistency checks, and full tree cleanup. Important symbols are `struct item` helpers (`item_create`, `item_insert`, `item_delete`, `item_delete_rcu`, `item_sanity`), `tag_tagged_items()`, `verify_tag_consistency()`, `item_kill_tree()`, and `tree_verify_min_height()`. Integration role: this is the core harness library used by most radix-tree tests; risks are tight coupling to private radix-tree internals such as `entry_to_node()`, tag bitmaps, `root_tag_get()`, and direct node traversal. Study note: `tag_tagged_items()` intentionally pauses every batch with `xas_pause()`/`rcu_barrier()` to mimic kernel writeback-style tagging patterns.
