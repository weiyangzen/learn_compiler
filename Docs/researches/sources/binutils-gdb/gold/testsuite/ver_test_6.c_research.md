# Research: sources/binutils-gdb/gold/testsuite/ver_test_6.c

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/ver_test_6.c`
- Purpose: tests that a common symbol in the main program overrides a versioned DSO symbol.
- Symbols/config: global `int t3_2;`, `main()` returns it. Integration: classic common-vs-shared-definition precedence case. Risk/study: no runtime setup; zero return indicates main-program common won.
