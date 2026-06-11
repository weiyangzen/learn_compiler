# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/rbtree.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/rbtree.c`
Purpose: positive API coverage for intrusive BPF rbtrees. It defines several roots/locks, comparator `less`, and programs covering add, nested roots, remove, array-of-roots handling, first/remove behavior, and aliasing after runtime-checked remove. Dependencies are `bpf_experimental.h` object, rbtree, and spin-lock APIs; risk is manual lifetime management via `bpf_obj_drop()` and lock discipline.
