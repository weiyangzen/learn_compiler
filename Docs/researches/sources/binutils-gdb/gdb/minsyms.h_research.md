# Research: sources/binutils-gdb/gdb/minsyms.h

Source group: `group-000330-12dbb28d654a`
Grouped report: `Docs/researches/groups/group-000330-12dbb28d654a_research.md`

## `sources/binutils-gdb/gdb/minsyms.h`
- Purpose: public API for minimal symbol handling.
- Important symbols/config: `bound_minimal_symbol`, `minimal_symbol_reader`, `lookup_msym_prefer`, and lookup/query APIs such as `lookup_minimal_symbol`, `lookup_minimal_symbol_text`, `lookup_minimal_symbol_by_pc_section`, `for_each_minimal_symbol`, and `find_minsym_type_and_address`.
- Dependencies: `function-view`, `deque`, objfile/program-space/type forward declarations.
- Integration role: defines how other GDB subsystems create minsym tables and query them without touching objfile internals directly.
- Risks: many APIs return lightweight wrappers or raw pointers into objfile-owned storage; callers must not assume standalone ownership or persistence across minsym-table rebuilds.
- Study notes: the header is a good map of minsym capabilities; pair it with `minsyms.c` to understand which lookups are linkage-name-only versus demangled-name aware.
