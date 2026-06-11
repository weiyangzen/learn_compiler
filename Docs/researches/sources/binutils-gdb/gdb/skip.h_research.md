# Research: sources/binutils-gdb/gdb/skip.h

Source group: `group-000354-74054285cfa8`
Grouped report: `Docs/researches/groups/group-000354-74054285cfa8_research.md`

## `sources/binutils-gdb/gdb/skip.h`
- Purpose: public declaration for skip-query functionality used elsewhere in GDB stepping logic.
- Exposes only `function_name_is_marked_for_skip (const char *, const symtab_and_line &)`, keeping all skiplist storage and CLI machinery private to `skip.c`.
- Dependency surface is intentionally tiny: only forward-declares `symtab_and_line`.
- Integration role: acts as the boundary between step-control code and skip subsystem implementation.
- Study note: this header shows the subsystem is queried by function name plus source location, which explains why `skip.c` supports combined file-and-function predicates.
