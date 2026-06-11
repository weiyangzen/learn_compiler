# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/premature-dummy-frame-removal.c

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/premature-dummy-frame-removal.c`
Purpose: inferior for testing GDB dummy-frame handling across `setjmp`/`longjmp`, especially when unwinding is intentionally disrupted near `break_bt_here`. Key symbols: global `jmp_buf env`, `worker()` calling `longjmp`, `test_inner()` using `setjmp(env)` with both direct-call and longjmp return paths, `break_bt_here()`, `some_func()`, and `main()`. Dependencies/integration: depends on `stdlib.h` and `setjmp.h`; pairs with the Python unwinder script in the next file. Risks/study notes: nonlocal control flow is the core complexity; comments document unreachable and resumed paths that the debugger should represent correctly.
