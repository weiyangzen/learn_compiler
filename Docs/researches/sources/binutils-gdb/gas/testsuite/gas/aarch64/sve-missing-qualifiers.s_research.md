# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-missing-qualifiers.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-missing-qualifiers.s`
Purpose: negative test for instructions that require explicit element qualifiers or structured operand forms. It targets newer/less common mnemonics such as `fmmla`, `bfscale`, `bfmul`, `smmla`, `ld1rob`, and `luti*`, using omitted or mismatched qualifiers like bare `z0` or malformed register lists. Integration role: parser/diagnostic coverage for qualifier enforcement. Study note: this is useful for identifying which instructions do not permit implicit lane-size deduction.
