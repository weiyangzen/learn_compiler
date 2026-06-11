# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-inline-stepping.c

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-inline-stepping.c`
Purpose is a controlled inline-stepping scenario where `foo()` is forced inline and `bar()` is forced non-inline. Important symbols are volatile `global_var`, labels `bar_label`, `main_label`, `main_label2`, `main_label3`, and attributes `noinline` vs `always_inline`. Integration role is to let GDB step from `main` through an inlined call site into a real callee. Study note: because `foo` is a one-line wrapper around `bar`, any debugger confusion is likely in inline frame synthesis, not code generation.
