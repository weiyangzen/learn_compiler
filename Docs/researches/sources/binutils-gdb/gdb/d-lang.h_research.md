# Research: sources/binutils-gdb/gdb/d-lang.h

Source group: `group-000295-61e662afa730`
Grouped report: `Docs/researches/groups/group-000295-61e662afa730_research.md`

## `sources/binutils-gdb/gdb/d-lang.h`
Purpose: public declarations for D support inside GDB. Main symbol is `builtin_d_type`, a struct holding pointers to all D builtin `type` objects; the header also declares parser, demangler, builtin-type accessor, namespace lookup helpers, and D value printing entry points. Dependencies are minimal here: `symtab.h` plus opaque forward use of GDB core types defined elsewhere. Integration role: shared contract across `d-lang.c`, `d-namespace.c`, `d-valprint.c`, and the D expression parser. Risk/study note: the comment explicitly warns that any additions to `builtin_d_type` must stay synchronized with D primitive type documentation/enums outside this file.
