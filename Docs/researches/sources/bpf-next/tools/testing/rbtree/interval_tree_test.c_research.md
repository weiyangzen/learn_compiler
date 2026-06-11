# Research: sources/bpf-next/tools/testing/rbtree/interval_tree_test.c

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/rbtree/interval_tree_test.c`
Purpose: userspace driver for the kernel interval-tree test suite. Important symbols are `usage()`, `interval_tree_tests()`, and `main()` parsing `-n/-p/-q/-s/-a/-m/-r` into globals supplied by the included `../../../lib/interval_tree_test.c`; it also depends on `maple_tree_init()`. Integration role: exposes the kernel interval-tree test harness as a CLI tool with tunable workload sizes. Study note: behavior is largely defined by the included kernel test source, with this file mostly providing option parsing and initialization.
