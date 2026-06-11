# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/protected-func-2b.S

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/protected-func-2b.S`
Purpose: runtime checker in assembly, with main-side override of `protected_func_1b`, validating address identity for protected function `1a`, return value correctness, and different address for `1b`. Integration role is end-to-end protected-function semantics test under property-enabled provider. Risk/study note: comparison against `protected_func_1a@GOTPCREL` shows expected canonical address source.
