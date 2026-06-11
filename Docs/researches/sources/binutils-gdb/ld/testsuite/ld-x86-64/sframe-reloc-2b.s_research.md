# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/sframe-reloc-2b.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/sframe-reloc-2b.s`
Purpose: COMDAT-group CFI entry with explicit LSDA, separate function `foo` with CFI, and `.gcc_except_table` label `lsda`. Integration role is testing SFrame/unwind relocation when one FDE may be discarded and LSDA comes from it. Risk/study note: comment makes LSDA-from-discarded-FDE the exact corner case.
