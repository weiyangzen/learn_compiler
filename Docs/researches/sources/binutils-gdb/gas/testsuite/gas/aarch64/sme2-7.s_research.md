# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-7.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-7.s`
Positive test for SME2 tuple-predicate `while*` instructions: `whilege`, `whilegt`, `whilehi`, `whilehs`, `whilele`, `whilelt`, `whilelo`, and `whilels`. It spans `.b/.h/.s/.d`, both `vlx2` and `vlx4`, and edge GPR operands like `xzr` and `x30`; integration-wise this exercises comparison-family encoding and predicate-destination validation. Study note: because each condition code repeats the same operand matrix, differences are about mnemonic decoding rather than syntax.
