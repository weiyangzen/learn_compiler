# Research: sources/binutils-gdb/sim/testsuite/bfin/issue139.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue139.S`
This is a multi-case regression for packed add/sub forms with `ASR`/`ASL`, optional saturation, and carry/overflow mode flags. Most cases check that `ASTAT` remains zero, while the final saturation case (`R1.L = 0x7fff`) expects `(_VS|_V|_V_COPY)` and specific packed results. Integration role: decode/flag correctness for several combined modifiers on one opcode family.
