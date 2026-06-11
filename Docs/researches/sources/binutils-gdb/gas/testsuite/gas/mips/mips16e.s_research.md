# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16e.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16e.s`
Core MIPS16e instruction test covering explicit compact jumps, auto-conversion of generic jumps, scheduling/swap constraints, sign/zero-extend ops, and rich `save/restore` encodings. Its integration role is broader than raw opcode coverage: it verifies canonicalization, reorder safety, and stack-frame macro encoding. Study note: the labeled `move` + jump cases are explicit anti-swap regressions.
