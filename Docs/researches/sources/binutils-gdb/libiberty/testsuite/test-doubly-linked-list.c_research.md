# Research: sources/binutils-gdb/libiberty/testsuite/test-doubly-linked-list.c

Source group: `group-000527-cc20a82f80a2`
Grouped report: `Docs/researches/groups/group-000527-cc20a82f80a2_research.md`

## `sources/binutils-gdb/libiberty/testsuite/test-doubly-linked-list.c`
- Purpose: exercises macro-generated doubly linked list operations using an `int` node type and wrapper carrying `first/last/size`.
- Important symbols/config: `LINKED_LIST_MUTATIVE_OPS_*` and `LINKED_LIST_MERGE_SORT_*` macros generate the implementation under test; `compare_nodes`, `run_test`, and `check` validate forward/backward traversal and wrapper metadata.
- Dependencies/integration/risks/study notes: depends on `doubly-linked-list.h`, stdlib/stdio/stdbool. Integration role is smoke-testing the header macro API. The test intentionally leaks allocated nodes and focuses on structural correctness, not allocator hygiene.
