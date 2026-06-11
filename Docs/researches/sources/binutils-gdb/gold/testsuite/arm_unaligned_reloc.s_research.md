# Research: sources/binutils-gdb/gold/testsuite/arm_unaligned_reloc.s

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_unaligned_reloc.s`
Creates deliberately unaligned `ABS32`, `REL32`, and `ABS16` data relocations by inserting a one-byte `padding` object before symbolized words/shorts. It is a focused static-data test; the visible comments explain why nonzero addends are used to keep disassembly readable.
