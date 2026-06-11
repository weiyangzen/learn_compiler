# Research: sources/binutils-gdb/gdb/x86-tdep.c

Source group: `group-000403-a0674f51b788`
Grouped report: `Docs/researches/groups/group-000403-a0674f51b788_research.md`

## `sources/binutils-gdb/gdb/x86-tdep.c`
- Purpose: small cross-x86 target-dependent helpers shared across nat/tdesc code.
- Important symbols: `x86_supply_ssp` and `x86_collect_ssp` move CET shadow-stack pointer values through the architecture’s `ssp_regnum`; `x86_in_indirect_branch_thunk` identifies `__x86_return_thunk` and `__x86_indirect_thunk[_reg]` by minimal symbol name.
- Dependencies/integration: depends on `i386_gdbarch_tdep` and symbol lookup via `lookup_minimal_symbol_by_pc`.
- Risks: thunk detection is purely name-based, so stripped/minsym-poor binaries or alternative thunk naming defeat it.
- Study notes: tiny file, but important for CET/shadow-stack support and indirect-thunk awareness.
