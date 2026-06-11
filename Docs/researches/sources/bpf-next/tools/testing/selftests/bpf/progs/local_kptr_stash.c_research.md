# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/local_kptr_stash.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/local_kptr_stash.c`
Purpose: positive tests for stashing local objects and refcounted objects inside map `__kptr`s and inside other local objects. Important symbols are `node_data` with nested `stashed_in_local_kptr`, `local_with_root` carrying a `bpf_rb_root`, maps `some_nodes` and `refcounted_node_stash`, helper `create_and_stash()`, and refcount flows via `bpf_refcount_acquire`. Study note: this file combines local kptrs, nested ownership, and rbtree membership in one place.
