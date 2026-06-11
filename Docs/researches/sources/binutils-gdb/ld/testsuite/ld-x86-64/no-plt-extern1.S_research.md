# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/no-plt-extern1.S

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/no-plt-extern1.S`
Purpose: provides `get_func`, `call_func`, and global data `func_p` implemented entirely via `func@GOTPCREL`. Integration role is producing the no-PLT access patterns that `no-plt-check1.S` validates. Study note: `func_p` in `.data.rel` records the symbol address in relocatable data, not a resolved code pointer at assembly time.
