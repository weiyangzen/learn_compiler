# Research: sources/binutils-gdb/libiberty/cp-demint.c

Source group: `group-000522-643f70d825b0`
Grouped report: `Docs/researches/groups/group-000522-643f70d825b0_research.md`

## `sources/binutils-gdb/libiberty/cp-demint.c`
- **Purpose:** auxiliary “component interface” layer for demangler ASTs; exposes builder/fill helpers and a heap-owning parse-to-components API without dragging in the full printer logic.
- **Important symbols:** `cplus_demangle_fill_component`, `cplus_demangle_fill_builtin_type`, `cplus_demangle_fill_operator`, `cplus_demangle_v3_components`.
- **Dependencies:** directly depends on tables and parser entrypoints exported from `cp-demangle.c` via `cp-demangle.h`, plus `demangle.h` public component definitions and libc allocation routines.
- **Integration role:** lets external code construct or obtain `demangle_component` trees programmatically. `cplus_demangle_v3_components` returns the root plus an owning allocation in `*mem` for caller-managed lifetime.
- **Risks:** ownership is manual and split across return value plus `*mem`. `cplus_demangle_fill_component` only accepts a subset of component kinds; newer AST node kinds added in `cp-demangle.c` may not automatically be supported here, so interface drift is a maintenance risk.
- **Study notes:** this file is thin glue. The interesting part is the contract: parse on heap, free `subs` immediately, and transfer `comps` ownership to the caller only on success.
