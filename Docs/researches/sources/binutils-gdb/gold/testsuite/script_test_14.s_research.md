# Research: sources/binutils-gdb/gold/testsuite/script_test_14.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/script_test_14.s`
- Purpose: fixture for `SORT_BY_INIT_PRIORITY` semantics over `.init_array`, `.fini_array`, `.ctors`, `.dtors`, and a control section `.sec`.
- Symbols/config: byte payloads encode expected sorted order; suffixes include `101`, `103`, `0103`, and bare names. Role: lets dump output show actual concatenation order. Risk/study: reserved-name rules differ across section families, which is exactly what the test exercises.
