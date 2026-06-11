# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-1-invalid.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-1-invalid.s`
Negative SME2/SVE2.1 test for `psel`, targeting operand-class mismatches, wrong predicate bank (`p` vs `pn`), illegal element selectors, and out-of-range lane indices. This is focused on the parser’s ability to distinguish predicate-as-container from predicate-as-selector operands.
