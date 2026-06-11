# Research: sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-tls.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-tls.c`
Thread-local storage fixture with `__thread` globals at global, static, and function-local static scope, plus `foo()` calling `pthread_testcancel()` to force pthread linkage. `main` breaks before calling `foo()`, giving GDB a place to compile expressions against TLS symbols. Risks are TLS model/toolchain differences and reliance on pthread linkage.
