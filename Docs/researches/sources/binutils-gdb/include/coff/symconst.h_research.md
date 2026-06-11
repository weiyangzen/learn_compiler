# Research: sources/binutils-gdb/include/coff/symconst.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/coff/symconst.h`
- Purpose and integration: constants for the ECOFF symbol/debug ABI described in `sym.h`. It provides numeric codes for glevels, language ids, storage classes, symbol types, type qualifiers, basic types, and some optimization codes.
- Important symbols and risks: `magicSym`/`magicSym2`, `lang*`, `sc*`, `st*`, `tq*`, and `bt*`. The explicit `langStdc` / `langCplusplus` collision is a notable compatibility hazard.
