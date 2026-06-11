# Research: sources/binutils-gdb/gold/testsuite/two_file_test.h

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/two_file_test.h`
- Purpose: shared interface for a large two-file linkage test suite.
- Symbols/config: prototypes `t1..t18`, globals `v2/v3/v4/v5`, function-pointer-returning helpers, string/wide-string constants/macros. Integration: used across multiple executable/shared-library/incremental-link variants. Risk/study: header documents each tested linkage pattern indirectly via symbol inventory.
