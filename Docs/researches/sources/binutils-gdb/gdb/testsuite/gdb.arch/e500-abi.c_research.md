# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/e500-abi.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/e500-abi.c`
PowerPC e500 SPE ABI exercise. It defines many 64-bit vector globals, initializes dummy vector values, and `vec_func` accepts a long mixed vector parameter list, performs SPE intrinsics like `__ev_and`/`__ev_or`, then returns a vector; `main` populates arguments with `__ev_create_*` helpers and calls `vec_func`, with comments documenting which arguments should go in registers vs stack. Dependencies are `<spe.h>` and SPE intrinsics. Integration role is strong ABI coverage for argument passing, return values, and register inspection. Risk is target-specific compiler lowering of SPE vector types.
