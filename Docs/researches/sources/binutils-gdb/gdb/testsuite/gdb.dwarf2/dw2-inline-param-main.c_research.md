# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-inline-param-main.c

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-inline-param-main.c`
This C file provides executable text and labels `cu_text_start`, `block_start`, `break_at`, `block_end`, and `cu_text_end` for an inline-parameter test. The body simply assigns to volatile `v` before and after a labeled breakpoint location. Integration is with the companion assembly that describes an inline subroutine and parameters over this block. Study note: the labels are the entire ABI surface for the test.
