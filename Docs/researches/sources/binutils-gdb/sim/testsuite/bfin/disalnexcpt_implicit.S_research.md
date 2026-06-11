# Research: sources/binutils-gdb/sim/testsuite/bfin/disalnexcpt_implicit.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/disalnexcpt_implicit.S`
This is a broad regression for instructions that implicitly carry disaligned-load semantics when issued in parallel with memory reads. After making `I0`..`I3` point at the same stack word with alignments 0,1,2,3, the macros exercise `BYTEPACK`, `BYTEUNPACK`, `SAA`, `BYTEOP1P`, `BYTEOP2P`, `BYTEOP3P`, `BYTEOP16P`, and `BYTEOP16M` paired with `[I#]` load forms, always expecting to read `0x12345678`. Integration role: parallel-issue memory semantics and implicit alignment handling, with a very wide instruction surface.
