# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/dw2-ref-missing-frame-func.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/dw2-ref-missing-frame-func.c`
C source that defines real code ranges and symbol anchors (`cu_text_start/end`, `func_nofb_start/end`, `func_loopfb_start/end`) for a missing-frame-base DWARF test, plus inline asm emitting a `.debug_aranges` CU range. It integrates with the separate hand-authored `.S` debug-info file and companion `main` file; the study note is that the source is mostly there to provide actual code addresses for synthetic DWARF references.
