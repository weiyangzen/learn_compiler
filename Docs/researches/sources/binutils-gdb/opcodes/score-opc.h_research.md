# Research: sources/binutils-gdb/opcodes/score-opc.h

Source group: `group-000576-c7ffd278b61e`
Grouped report: `Docs/researches/groups/group-000576-c7ffd278b61e_research.md`

## `sources/binutils-gdb/opcodes/score-opc.h`
- Purpose: header-local Score opcode table and template definitions. It exposes `struct score_opcode` plus a large `static score_opcodes[]` initializer.
- Important symbols: `struct score_opcode` and the opcode/template table itself. The templates use the same mini-language seen in `score-dis.c`.
- Dependencies: `bfd_vma` must be available from includers; otherwise this header is self-contained data.
- Integration role: it appears to provide the Score opcode table to translation units that want a compile-time-local copy rather than linking to a single definition.
- Risks: because the table is `static` in a header, every includer gets a private copy; this is easy to let drift from the separate table embedded in `score-dis.c`, and visible differences already exist in this subset; unlike `score-dis.c`, the visible table here does not end with a `{0,0,NULL}` sentinel, so any sentinel-based iteration would require extra care.
- Study notes: this header is data only. If researching Score behavior, compare it against `score-dis.c` carefully instead of assuming the copies are identical.
