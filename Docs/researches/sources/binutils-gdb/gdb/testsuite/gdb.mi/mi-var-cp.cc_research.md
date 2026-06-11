# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-var-cp.cc

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-var-cp.cc`
C++ varobj/reference-path test suite with embedded MI directives, covering reference updates, base classes through references, references to pointers/structs, path-expression generation across inheritance and arrays, and anonymous structs/unions. It is rich in debugger-facing expectations rather than runtime logic; the core study point is that many scenarios exist only to force GDB to synthesize correct display and path expressions.
