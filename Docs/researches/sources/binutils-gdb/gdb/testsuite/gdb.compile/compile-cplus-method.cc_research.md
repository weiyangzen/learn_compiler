# Research: sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus-method.cc

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus-method.cc`
Method-call overload stress test with many `A::get_var` overloads, static methods `get_1`/`get_2`, free overloads of `get_value`, and a pointer-to-member-function `PMF`. `main` exercises calls through object, pointer, const-reference, overloaded literals, and `a->*pmf`, which makes it a strong debugger expression-compiler coverage case. Risk is overload resolution and member-function pointer ABI complexity.
