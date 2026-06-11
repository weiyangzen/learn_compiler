# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-dup-frame.c

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-dup-frame.c`
This C file is just the source template for the companion assembly: `stop_frame` does nothing, `first_frame` calls it, and `main` calls `first_frame`. Its only substantive note is the comment that the companion `.S` modifies debug info for `stop_frame`. Integration is therefore as readable provenance for the generated machine/debug layout. Study value is low by itself; the interesting behavior lives in the assembly CFI edits.
