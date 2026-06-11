# Research: sources/binutils-gdb/gdb/testsuite/gdb.compile/compile.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile.c`
C-only analogue of the large compile fixture: macros, enums, vector types, complex/boolean fields, shadowed locals, VLA, globals, and a breakpoint before `no_args_or_locals()`. Important symbols include `struct_object`, `union_object`, `globalvar`, `swa`, and many shadowed names (`globalshadow`, `staticshadow`, `externed`, `unresolved`). Integration role is wide expression-compiler coverage in C mode; main risk is correct shadow/scope/type handling rather than runtime behavior.
