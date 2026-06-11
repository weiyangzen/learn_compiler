# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-objfile-overlap-outer.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-objfile-overlap-outer.S`
This companion assembly defines `outer_before`, a raw symbol `outer_inner`, and `outer_after`, then a CU whose range list covers only the before/after functions and leaves the middle region open. It integrates with `dw2-objfile-overlap-inner.S` to model overlapping address spaces across object files. Important details are the two subprogram DIEs, the range list with two spans, and shared `/tmp`/`outer.c` line metadata. Study note: the unlabeled middle `outer_inner` gap is intentional and is the overlap slot another objfile can occupy.
