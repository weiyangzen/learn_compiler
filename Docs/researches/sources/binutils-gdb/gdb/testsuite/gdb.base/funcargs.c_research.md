# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/funcargs.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/funcargs.c`
Large ABI stress test for inferior calls and argument/value inspection. It defines many globals of scalar, pointer, struct, union, optional `_Complex`, nested recursive, `alloca`, indirect-call, and trampoline scenarios; key configuration is `TEST_COMPLEX`, `HAVE_STACK_ALLOCA`, and platform-specific `alloca` setup. Integration role is broad calling-convention coverage for GDB’s call/print/step machinery; main risks are target ABI differences, optimizer elision, and special handling around `alloca`, trampolines, and complex types.
