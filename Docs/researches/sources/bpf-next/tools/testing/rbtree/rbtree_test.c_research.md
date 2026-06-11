# Research: sources/bpf-next/tools/testing/rbtree/rbtree_test.c

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/rbtree/rbtree_test.c`
Purpose: userspace driver for the kernel rbtree test suite. Important symbols are `usage()`, `rbtree_tests()`, and `main()` parsing `-n/-p/-c/-r` into globals owned by `../../../lib/rbtree_test.c`. Integration role: minimal wrapper turning the in-kernel rbtree tests into a command-line executable. Study note: unlike the interval-tree variant, there is no extra subsystem initialization beyond invoking the included test entry points.
