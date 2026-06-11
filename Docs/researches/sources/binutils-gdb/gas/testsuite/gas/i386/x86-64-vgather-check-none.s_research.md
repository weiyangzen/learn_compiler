# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-vgather-check-none.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-vgather-check-none.s`
Same shared gather corpus as the error wrapper, but prepends `.operand_check none` before including `x86-64-vgather-check.s`. Its integration role is comparing gather acceptance under relaxed operand checking, making the assembler directive itself the important configuration knob. Risk: if operand-check policy changes, this file can flip from permissive to redundant or vice versa.
