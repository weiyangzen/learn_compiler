# Research: sources/bpf-next/lib/test_ida.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_ida.c`
- Purpose: in-kernel regression suite for the IDA allocator API.
- Important symbols: counters `tests_run/tests_passed`, `IDA_BUG_ON`, scenario helpers `ida_check_alloc/destroy/leaf/max/conv/bad_free/find_first`, global `DEFINE_IDA(ida)`, `ida_checks()` init.
- Dependencies/config: `linux/idr.h` APIs such as `ida_alloc`, `ida_alloc_min`, `ida_free`, `ida_destroy`, `ida_exists`, `ida_find_first_range`.
- Integration role: validates allocator semantics, edge conditions, max-ID handling, bad frees, and empty-state invariants.
- Risks/study notes: final return logic is inverted-looking: it returns `0` when not all tests pass and `-EINVAL` when they do, matching “module load as test result” style rather than normal success semantics. Warnings from intentional bad frees are explicitly expected.
