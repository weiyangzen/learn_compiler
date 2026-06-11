# Research: sources/bpf-next/lib/rbtree_test.c

Source group: `group-003981-4eead9a23caf`
Grouped report: `Docs/researches/groups/group-003981-4eead9a23caf_research.md`

## `sources/bpf-next/lib/rbtree_test.c`
- Purpose: loadable kernel self-test/benchmark for normal, cached, and augmented red-black trees.
- Important symbols: `struct test_node`, insertion/erase helpers, `RB_DECLARE_CALLBACKS_MAX(...)` for augmentation, `check()`/`check_augmented()`, `basic_check()`, `augmented_check()`, `rbtree_test_init()`.
- Dependencies: `prandom_u32_state()`, module params (`nnodes`, `perf_loops`, `check_loops`, `seed`), cycle counter `get_cycles()`, kmalloc helpers, rbtree APIs.
- Integration role: validates ordering, coloring, black-height properties, postorder traversal, cached-root helpers, and augmentation propagation under randomized workloads.
- Risks: test deliberately returns `-EAGAIN` from init to auto-unload; duplicate keys are allowed and always inserted to the right, so ordering check only enforces nondecreasing keys.
- Study notes: augmentation stores subtree max of `val`; verification recomputes subtree maxima from children to ensure callbacks stay consistent across updates.
