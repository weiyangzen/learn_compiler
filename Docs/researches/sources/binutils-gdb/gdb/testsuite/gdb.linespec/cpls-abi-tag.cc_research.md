# Research: sources/binutils-gdb/gdb/testsuite/gdb.linespec/cpls-abi-tag.cc

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.linespec/cpls-abi-tag.cc`
ABI-tag resolution test using GNU `abi_tag` attributes on functions, overloads, constructors/destructors, globals, and parameter types. Its role is making mangled names carry tag metadata so linespec completion/breakpoint matching can ignore or surface tags correctly; the main dependency is GNU C++ attribute support.
