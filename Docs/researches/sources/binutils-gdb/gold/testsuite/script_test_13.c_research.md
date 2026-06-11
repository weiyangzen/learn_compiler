# Research: sources/binutils-gdb/gold/testsuite/script_test_13.c

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/script_test_13.c`
- Purpose: minimal relocation producer: global pointer `pa` initialized to external `a`.
- Symbols/deps: `extern int a; int* pa = &a;`. Integration: forces internally created dynamic relocation sections for ordering tests. Risk/study: test value is the relocation, not runtime behavior.
