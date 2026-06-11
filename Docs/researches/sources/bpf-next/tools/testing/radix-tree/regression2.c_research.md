# Research: sources/bpf-next/tools/testing/radix-tree/regression2.c

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/radix-tree/regression2.c`
Purpose: reproduces a stale-root-tag bug that could hang tagged gang lookup after range retagging and tree height changes. Important symbols are the local page-tag aliases (`PAGECACHE_TAG_*`), `mt_tree`, `page_alloc()`, and `regression2_test()`, which exercise `tag_tagged_items()`, tag clear/set, insert/delete, and `radix_tree_gang_lookup_tag_slot()`. Integration role: constructs the exact bad-state progression described in the header comment and verifies the lookup returns instead of looping forever; risk is direct dependence on tag propagation semantics and historical radix-tree internals. Study note: the comment on `start = 1` documents an important harness choice to avoid trivial early return masking the target behavior.
