# Research: sources/bpf-next/lib/tests/test_list_sort.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/tests/test_list_sort.c`
Purpose: validates `list_sort()` correctness, stability, and structural integrity on a long randomized linked list. The chosen length is shaped to exercise multiple merge cases in the implementation.

Important symbols/config: `struct debug_el` wraps `list_head` with poison fields and serial numbers; `cmp()` uses `check()` to validate element identity and canary preservation during sort callbacks. `TEST_LIST_LEN` and serial ordering are used to assert stable ordering for equal keys.

Dependencies/integration: depends on `list_sort`, linked-list helpers, KUnit-managed allocations, and kernel random helpers. `test->priv` stores the authoritative element table so the comparator can detect phantom/corrupted nodes.

Risks/study notes: comparator returns `ela->value - elb->value`, which is acceptable here given bounded random values but is a pattern worth treating carefully elsewhere. This test is useful for studying list-sort stability guarantees, not just ascending order.
