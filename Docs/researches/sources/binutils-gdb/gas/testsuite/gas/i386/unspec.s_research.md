# Research: sources/binutils-gdb/gas/testsuite/gas/i386/unspec.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/unspec.s`
Intentionally mixes incompatible vector widths and operand classes for AVX/FMA/gather-like instructions in both syntaxes; role is negative/unspecified-behavior coverage for operand consistency checks; risk is the assembler quietly accepting width-mismatched forms.
