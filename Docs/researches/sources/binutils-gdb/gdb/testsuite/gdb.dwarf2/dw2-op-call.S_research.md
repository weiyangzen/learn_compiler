# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-op-call.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-op-call.S`
This file tests DWARF expression operators `DW_OP_call2` and `DW_OP_call4`. Important symbols are data objects `array1`, `array2`, `array3`, variable DIEs whose locations are computed by calling the `array1` location expression and adding a constant offset, plus `arraycallnoloc` calling into a variable whose location list is empty (`arraynoloc`). Integration role is expression-evaluator coverage for location composition and failure on empty-called locations. Study note: the contrast between working `array2`/`array3` and deliberately broken `arraycallnoloc` is the central risk surface.
