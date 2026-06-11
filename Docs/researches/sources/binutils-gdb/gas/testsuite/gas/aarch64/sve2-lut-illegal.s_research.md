# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-lut-illegal.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-lut-illegal.s`
Negative tests for `luti2`/`luti4`, using macros to cover operand mismatches, empty tuples, wrong tuple sizes, disallowed types, bad arity, typos, missing qualifiers, misplaced indices, missing indices, and range errors. The interesting integration detail is that these opcodes combine tuple parsing with indexed-vector syntax, so parser ambiguity is a primary risk.
