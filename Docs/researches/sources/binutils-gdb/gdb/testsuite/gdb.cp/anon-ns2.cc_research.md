# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/anon-ns2.cc

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/anon-ns2.cc`
Definition side for anonymous namespace tests: overloaded `doit1`, nested namespace `A`, inner anonymous namespaces, classes `one`, `two`, `three`, and `doit()` invoking all constructors/functions. This generates many anonymous-namespace-qualified symbols and overload sets for GDB name lookup and demangling. Risk is compiler-specific anonymous-namespace naming, but that is the point.
