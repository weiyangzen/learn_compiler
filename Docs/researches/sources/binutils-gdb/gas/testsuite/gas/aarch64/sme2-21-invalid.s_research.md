# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-21-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-21-invalid.s`
Negative file for predicate-controlled outer-product ops like `bmopa`, targeting wrong accumulator type/size, illegal predicate registers (`p8`), and out-of-range ZA banks (`za4.s`). It is concise but directly tests the operand-type contract: ZA `.s`, low predicate range, and scalar `z?.s` sources. Good sanity test for mnemonic family gating.
