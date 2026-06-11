# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/fission-multi-cu.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/fission-multi-cu.c`
Small C program with inline-asm labels `line_label_N` and `func_label`/`main_label`, plus a fake parameter storage global `global_param`. The labels are the important symbols: they let the surrounding test fabricate or map debug line/parameter metadata across multiple compilation units without depending on compiler-generated addresses. Risk is none in behavior, but the study note is that the asm labels are the stable ABI surface the DWARF-side test code anchors to.
