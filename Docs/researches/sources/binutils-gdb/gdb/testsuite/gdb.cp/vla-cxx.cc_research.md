# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/vla-cxx.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/vla-cxx.cc`
Purpose: GNU C++ VLA and `typeof` fixture. It creates `int vla[z]`, reference typedefs to the VLA type, a `container`/`element` self-reference pair, and a pointer `typeof(vla) *ptr`; GNU extensions are explicitly relied on. Integration role is debugger support for runtime-sized array types and references to them.
