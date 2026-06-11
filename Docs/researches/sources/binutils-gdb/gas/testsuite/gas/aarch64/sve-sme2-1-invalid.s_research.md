# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-sme2-1-invalid.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-sme2-1-invalid.s`
Purpose: negative coverage for SME2.1 `pn` predicate-as-counter operands. It rejects wrong element sizes for `pfalse`, illegal moves between `pn` and ordinary predicates, and invalid `ldr/str` base or displacement forms including `xzr` base and out-of-range `mul vl` offsets. Integration role: ensures SME2.1 syntax is not accepted too loosely by reusing SVE predicate rules.
