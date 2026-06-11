# Research: sources/bpf-next/lib/test_fortify/read_overflow-memchr.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_fortify/read_overflow-memchr.c`
- Purpose: one-case fortify test for out-of-bounds read detection in `memchr`.
- Important symbols: `TEST` macro expands to `memchr(small, 0x7A, sizeof(small) + 1)`.
- Dependencies/config: includes `test_fortify.h`, which supplies the arrays and `do_fortify_tests()`.
- Integration role: per-file input consumed by the Makefile/shell harness.
- Risks/study notes: expected result is compile-time warning or unresolved fortify helper symbol, not runtime execution.
