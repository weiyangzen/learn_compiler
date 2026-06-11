# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/property-x86-5a.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/property-x86-5a.s`
Purpose: note with NEEDED `0x1` followed by USED `0x0`, plus trivial `_start` byte. Integration role is edge-case validation for zero used bits with nonzero needed bits. Risk/study note: ordering and duplicate alignments are both interesting.
