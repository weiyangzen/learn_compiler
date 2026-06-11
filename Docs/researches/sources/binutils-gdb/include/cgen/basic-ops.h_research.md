# Research: sources/binutils-gdb/include/cgen/basic-ops.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/cgen/basic-ops.h`
- Purpose and integration: macro/inline semantics library for CGEN-generated interpreters and simulators. It supplies arithmetic, logical, compare, extend/truncate, rotate declarations, and subword extraction helpers for `BI/QI/HI/SI/DI`.
- Important symbols and risks: most ops are macros (`ADDQI`, `DIVSI`, `ZEXTQIDI`, etc.), with optional function-backed `DI` ops under `DI_FN_SUPPORT`; `SUBWORD*` helpers define endian-independent word numbering. Risks are classic macro hazards (argument side effects), reliance on caller-provided `BI`, and C signed-shift/overflow semantics leaking into architectural behavior if backends are not careful.
