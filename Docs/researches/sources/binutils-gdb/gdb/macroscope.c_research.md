# Research: sources/binutils-gdb/gdb/macroscope.c

Source group: `group-000327-8034c87e7a31`
Grouped report: `Docs/researches/groups/group-000327-8034c87e7a31_research.md`

## `sources/binutils-gdb/gdb/macroscope.c`
- Purpose: resolves which macro table and source line are in scope for a query, and maintains the user-defined macro table.
- Important symbols: `macro_user_macros`, `sal_macro_scope`, `user_macro_scope`, `default_macro_scope`, `standard_macro_lookup`.
- Scope resolution: maps a `symtab_and_line` to a `macro_scope` by locating the included source file within a compilation unit’s macro table; falls back to the compilation unit main file or user macro scope when needed.
- User macros: `INIT_GDB_FILE` allocates a mutable macro table named `"<user-defined>"` and enables redefinitions.
- Dependencies: macro table/source APIs, symtab/source/frame state, current inferior/program-space access, complaint reporting.
- Integration role: central policy layer used by command handlers and expansion logic to decide visibility and precedence; user-defined macros override file-sourced macros.
- Risks: fallback when the symtab file is absent from macro info is heuristic and complaint-based, not exact; scope depends on selected frame or current source position.
- Study notes: this file explains why macro commands can still work without a valid frame by falling back to current listing position or user macros.
