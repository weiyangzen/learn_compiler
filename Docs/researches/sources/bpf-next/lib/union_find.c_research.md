# Research: sources/bpf-next/lib/union_find.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/union_find.c`
Purpose: minimal disjoint-set / union-find implementation with path compression and union by rank. It exposes only `uf_find()` and `uf_union()`.

Important symbols/config: `struct uf_node` is external in `<linux/union_find.h>`; `uf_find()` compresses by halving (`node->parent = parent->parent`) while walking upward. `uf_union()` merges roots by `rank`, incrementing on ties.

Dependencies/integration: standalone algorithmic helper with no locking or allocation logic. Intended as a generic library primitive for callers that manage node lifetimes themselves.

Risks/study notes: nodes must be initialized so `parent == self` and rank is sane; this file does not validate inputs. The path-compression strategy is iterative and lightweight, good for kernel stack discipline.
