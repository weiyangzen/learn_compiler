# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/vla-ptr.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/vla-ptr.c`
Exercises VLA decay and parameter typing: `foo(int n, int vla_ptr[n])` receives a true VLA parameter, while `bar(int *vla_ptr)` receives the decayed form. `vla_func` also creates a VLA typedef and passes both arrays through marked breakpoint sites. Integration role is debugger type rendering and pointer/value inspection for VLA-related parameters; risk is mostly around debug info fidelity.
