# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-5.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-5.s`
Full SME2 positive test for 32-bit tuple memory instructions. Important coverage includes contiguous and strided tuple groups, non-temporal variants, `pn` predicates, edge register tuples around `z31`, and register-offset forms using `lsl #2`; integration-wise it exercises the assembler’s SME2 tuple-memory encoding tables. Study note: the interesting difference from the SVE2.1 version is the extra strided tuple syntax.
