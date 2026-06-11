# Research: sources/bpf-next/include/linux/interval_tree.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/interval_tree.h`
- Purpose: generic interval-tree node/API declaration on top of cached rbtrees, plus a span iterator that alternates between covered and uncovered ranges.
- Important symbols/config: `struct interval_tree_node` stores `start`, inclusive `last`, and augmented `__subtree_last`; core APIs are `interval_tree_insert/remove`, `interval_tree_iter_first/next`, and `interval_tree_subtree_search`; `struct interval_tree_span_iter` exposes hole/used spans with `is_hole` tri-state.
- Dependencies/integration/risks/study notes: depends only on `linux/rbtree.h` here, with implementation elsewhere. Inclusive interval endpoints are easy to misuse, especially when mixing with half-open ranges. Span iteration is greedy and returns coverage classification rather than nodes, so consumers must not assume per-node granularity.
