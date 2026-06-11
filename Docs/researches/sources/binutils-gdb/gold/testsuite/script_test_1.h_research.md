# Research: sources/binutils-gdb/gold/testsuite/script_test_1.h

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/script_test_1.h`
- Purpose: shared declarations for linker-script symbol-value tests.
- Symbols/deps: `check_int(intptr_t, intptr_t)`, `check_ptr(int*, int*)`, `<stdint.h>`. Integration: separates assertion helpers from test cases. Risk/study: uses `intptr_t` because the test compares symbol addresses numerically.
