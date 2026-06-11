# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-catch-cpp-exceptions.cc

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-catch-cpp-exceptions.cc`
C++ exception-flow target with `bar` throwing `my_exception`, `foo` catching and rethrowing on the second loop iteration, and `main` catching again. It gives MI catchpoint tests two throws and two catch sites with deterministic control flow; the class content is irrelevant beyond having a user-defined exception type.
