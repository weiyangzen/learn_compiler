# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/call-c.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/call-c.cc`
Purpose: mixed C/C++ call-resolution testcase covering free functions, methods, handles, and varargs. Symbols/deps: `func`, class `Foo`, `typedef Foo *FooHandle`, `extern "C" int foo(int)`, `sum_vararg_int`, and two `vararg_func` overloads. Role/risks/notes: breakpoint is on a member call through a reference-to-pointer; the overload/vararg surface is the real payload, not the runtime math.
