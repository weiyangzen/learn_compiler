# Research: sources/bpf-next/lib/interval_tree.c

Source group: `group-003974-3b4f15e3995f`
Grouped report: `Docs/researches/groups/group-003974-3b4f15e3995f_research.md`

## `sources/bpf-next/lib/interval_tree.c`
- Purpose: instantiates the generic interval-tree template for `struct interval_tree_node` and optionally provides span/hole iteration helpers.
- Important symbols: macro instantiation via `INTERVAL_TREE_DEFINE(...)` exports `interval_tree_insert()`, `interval_tree_remove()`, `interval_tree_subtree_search()`, `interval_tree_iter_first()`, and `interval_tree_iter_next()`; under `CONFIG_INTERVAL_TREE_SPAN_ITER`, span helpers `interval_tree_span_iter_first()`, `_next()`, and `_advance()`.
- Dependencies: generic interval-tree template machinery and `rb_root_cached`.
- Integration role: thin adapter layer that turns the macro-generated generic implementation into the concrete kernel interval-tree API.
- Risks: span iteration depends on sorted interval traversal and treats `last + 1 == next->start` as contiguous; callers must use the same interval semantics as the core tree (`start`/`last` inclusive).
- Study notes: span mode alternates between “used” spans and “hole” spans across a requested index range, collapsing overlapping/adjacent nodes into a single used run.
