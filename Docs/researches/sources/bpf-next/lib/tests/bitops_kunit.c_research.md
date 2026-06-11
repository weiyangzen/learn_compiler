# Research: sources/bpf-next/lib/tests/bitops_kunit.c

Source group: `group-003985-dd3ddbb1e1b3`
Grouped report: `Docs/researches/groups/group-003985-dd3ddbb1e1b3_research.md`

## `sources/bpf-next/lib/tests/bitops_kunit.c`
- Purpose: parameterized KUnit tests for common bitmap bit operations and `get_count_order*()` helpers.
- Important symbols/config: `KUNIT_ARRAY_PARAM_DESC(bitops, ...)` and `KUNIT_ARRAY_PARAM_DESC(order, ...)` generate parameter sets; `CONFIG_64BIT` adds `test_get_count_order_long()`.
- Dependencies: `<linux/bitops.h>`, bitmap helpers like `DECLARE_BITMAP`, `bitmap_zero`, `find_first_bit`, and KUnit.
- Integration role: verifies basic set/clear/change/test-and-* semantics on selected bit numbers and validates count-to-order rounding rules.
- Risks: exercises only single-threaded semantics and a handful of bit positions; it does not probe atomicity or memory-order guarantees of the bitops API.
- Study notes: the file is narrowly scoped and easy to map one test function to one public helper family.
