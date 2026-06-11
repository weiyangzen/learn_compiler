# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-tmop-f8f32.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-tmop-f8f32.s`
Positive TMOP coverage for 8-bit inputs accumulating into `za?.s`. It varies ZA bank, tuple base, scalar source register, and lane index exactly as other TMOP files do. Integration-wise this ensures the assembler distinguishes the widened accumulator shape from the halfword-accumulator cases.
