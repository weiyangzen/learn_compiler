# Research: sources/binutils-gdb/gdb/gdb-demangle.h

Source group: `group-000308-9a83e6627b30`
Grouped report: `Docs/researches/groups/group-000308-9a83e6627b30_research.md`

## `sources/binutils-gdb/gdb/gdb-demangle.h`
- Purpose: public demangling globals and helper declaration.
- Important symbols/configuration: exported booleans `demangle` and `asm_demangle`, plus `is_cplus_marker(int)`.
- Dependencies: none beyond standard GDB headers in users.
- Integration role: lets other code check current demangling policy before printing symbols or parsing candidate C++-mangled names.
- Risks: global mutable flags affect display behavior process-wide.
- Study notes: very small API; behavior is implemented in `gdb-demangle.c`.
