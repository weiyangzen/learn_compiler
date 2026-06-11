# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/pagethrash.c

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/pagethrash.c`
Memory locality/page-fault workload that allocates `thrashmb` megabytes, page-aligns the usable region manually, touches every page while timing each touch with a `stopwatch_t`, then frees and logs totals. It depends on `stopwatch.h` and `getpagesize`; its integration role is page-thrash timing for the test suite, and the key study note is that stopwatch overhead is part of what is being measured, not just fault cost.
