# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-epilogue-begin.c

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-epilogue-begin.c`
This source creates labeled points in `trivial`, `watch`, and `main` to exercise prologue/epilogue recognition. Important symbols are `trivial_label`, `watch_label`, `watch_start`, `watch_reassign`, `watch_end`, `main_label`, `main_fun_call`, and `main_epilogue`; inline asm moves to `%rax` make instruction boundaries predictable. Integration role is as source/line anchor material for tests about `DW_AT_epilogue_begin` or stepping near epilogues. Study note: local `watch` state changes are simple, but labels segment the control-flow phases very deliberately.
