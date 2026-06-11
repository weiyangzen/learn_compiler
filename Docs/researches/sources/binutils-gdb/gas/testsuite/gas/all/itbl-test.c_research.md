# Research: sources/binutils-gdb/gas/testsuite/gas/all/itbl-test.c

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/all/itbl-test.c`
Standalone C harness for instruction-table testing: parses an itbl file, assembles/disassembles lines from an asm file via `itbl_*` APIs, and tests register name/value mapping. Important symbols are `main`, `test_reg`, and the `itbl-ops.h` dependency; study note: it is runtime tooling for tests, not test input itself.
