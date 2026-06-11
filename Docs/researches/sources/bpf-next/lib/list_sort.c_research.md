# Research: sources/bpf-next/lib/list_sort.c

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/list_sort.c`
- Purpose: stable in-place mergesort for kernel `list_head` circular doubly linked lists.
- Important symbols/configuration: internal `merge()` and `merge_final()`, exported `list_sort()`, documented comparator contract and stability guarantees.
- Dependencies/integration: temporarily converts the circular doubly linked list into null-terminated singly linked runs, then restores `prev` links in the final merge.
- Risks/study notes: correctness depends on `cmp` obeying antisymmetry/transitivity. The implementation is performance-tuned and intentionally subtle; the long state-machine comment is the main study aid.
