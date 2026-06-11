# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-prologue-xmm.s

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-prologue-xmm.s`
Pregenerated assembly/DWARF for the variadic-XMM prologue case. `func` allocates 72 bytes, spills GPR varargs homes, conditionally saves `%xmm0`..`%xmm7` with `movaps`, then stores `i` into global `v`; debug info describes `func`, `marker`, `main`, and globals `v`/`fail`. Integration role is exact instruction-and-CFI input for GDB’s amd64 prologue skip logic. Risk is codegen brittleness around varargs ABI details and the `%al`-guarded XMM save block.
