# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/ptwrite.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/ptwrite.c`
Portable C source for PTWRITE tests, calling intrinsic `_ptwrite32` in `ptwrite1` and `ptwrite2`, then invoking both from `main`. It depends on `<immintrin.h>` and a compiler/target supporting `-mptwrite`. Integration role is the source baseline for the generated x86/x86_64 assembly fixtures.
