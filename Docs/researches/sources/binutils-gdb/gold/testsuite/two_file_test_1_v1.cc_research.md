# Research: sources/binutils-gdb/gold/testsuite/two_file_test_1_v1.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/two_file_test_1_v1.cc`
- Purpose: intentionally wrong/stubby alternate version for incremental-link tests.
- Symbols/config: several tests return incorrect expectations (`t1/t2/t3`), `t18` stubbed to `true`; other structure mirrors primary file. Integration: baseline binary is rebuilt incrementally with the real file to ensure updates propagate. Risk/study: differences are deliberate test vectors, not bugs.
