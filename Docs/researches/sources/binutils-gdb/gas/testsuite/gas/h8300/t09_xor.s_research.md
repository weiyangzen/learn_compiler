# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/t09_xor.s

Source group: `group-000226-d699c761813e`
Grouped report: `Docs/researches/groups/group-000226-d699c761813e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/t09_xor.s`
H8/300SX opcode matrix for `xor` across `.b/.w/.l`, immediate/register/memory operands, and nearly every addressing form rooted at `_start`; `.h8300sx` enables the extended register/address syntax and the trailing hex comments document expected encodings. It integrates as assembler regression coverage for operand-size selection and EA encoding; main risks are comment drift, the sheer duplication making maintenance errors easy, and limited study of illegal forms or relocation-specific cases.
