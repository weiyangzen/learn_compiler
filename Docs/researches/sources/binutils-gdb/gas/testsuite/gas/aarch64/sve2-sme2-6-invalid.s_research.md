# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-6-invalid.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-6-invalid.s`
Negative tests for `sqrshrn`, covering bad pair ranges, illegal immediate values (`#0`, too large, register instead of immediate), wrong widths, and `movprfx` incompatibility. The main study point is type-dependent shift range enforcement during parsing.
