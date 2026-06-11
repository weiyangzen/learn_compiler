# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-canonicalize-type.S

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-canonicalize-type.S`
Purpose: hand-written DWARF C++ type-name canonicalization test. It defines `main` and a subprogram `f` with parameters whose types are named like `typename<sizeof(int)>`, `C::operator new(int)`, and `C::operator delete[](void *)`.
Important symbols/configuration: `SYMBOL_PREFIX`/`SYMBOL()` macros for platform symbol naming, several base-type DIEs with parser-hostile C++ spellings, and formal parameters named `param_*`. Dependencies/integration: GDB should canonicalize or at least robustly parse these type names when building symbol/type tables. Risks/study notes: comments admit some `new[]/delete[]` syntax may be unsupported, so this is explicitly a parser edge-case fixture.
