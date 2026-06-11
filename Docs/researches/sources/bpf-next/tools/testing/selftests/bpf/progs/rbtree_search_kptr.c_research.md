# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/rbtree_search_kptr.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/rbtree_search_kptr.c`
Purpose: search/traversal coverage where tree nodes themselves hold `__kptr` payloads. `rbtree_search_kptr()` and `_ref()` allocate nodes and payloads, validate payload retrieval via temporary `bpf_kptr_xchg(..., NULL)` while traversing, then fully drain the trees; `non_own_ref_kptr_xchg_no_lock()` is a negative case using a non-owning tree reference without lock protection. Study note: this file combines rbtree ownership rules with kptr lock discipline.
