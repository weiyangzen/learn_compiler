# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/no-plt-check1.S

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/no-plt-check1.S`
Purpose: runtime checker for no-PLT function pointer/address semantics; it calls `get_func`, compares against `func@GOTPCREL`, validates stored pointer `func_p`, and exercises both `func` and `call_func`. Depends on `no-plt-extern1.S`, `no-plt-func1.c`, libc `puts/abort`. Integration role is verifying GOT-indirect no-PLT calls behave consistently at runtime. Risk/study note: LP64 vs non-LP64 branches show the test is width-sensitive.
