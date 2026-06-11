# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-unwind.c

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-unwind.c`
Purpose: unwinder edge-case where `main` immediately follows another function body without an epilogue gap. Inline assembly emits `gdb1435` and `main` back-to-back, both calling `trap`. Integration role is PC-to-frame/function boundary handling when one function falls directly into the next in the text layout.
