# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/rbtree_search.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/rbtree_search.c`
Purpose: test tree traversal helpers `bpf_rbtree_root/left/right` and multi-tree membership via refcounted nodes. `rbtree_search()` inserts nodes into two differently-keyed roots, walks `groot0` toward `lookup_key`, garbage-collects visited nodes, acquires a reference to the match, then removes it from `groot1`; macro-generated programs validate spin-lock requirements and verifier return types for traversal helpers. Dependencies are `bpf_refcount_acquire`, `can_loop`, and intrusive-tree helpers; risk is deliberate reliance on lock-held non-owning references.
