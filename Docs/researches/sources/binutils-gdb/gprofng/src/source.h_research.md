# Research: sources/binutils-gdb/gprofng/src/source.h

Source group: `group-000476-b85bd1f9610c`
Grouped report: `Docs/researches/groups/group-000476-b85bd1f9610c_research.md`

## `sources/binutils-gdb/gprofng/src/source.h`
- Purpose: minimal source-file metadata structure used by profiling/symbol code.
- Important symbols/config: `Source_File` fields `name`, `ncalls`, `num_lines`, `nalloced`, and generic per-line storage `void **line`.
- Dependencies: none beyond C types.
- Integration role: referenced by symbol-table entries (`symtab.h`) to attach file/line context to functions/basic blocks.
- Risks: `line` is untyped and ownership/lifetime are external; linked-list layout (`next`) suggests manual memory management.
- Study notes: this is a compatibility-style C struct rather than a richer C++ model, likely inherited from older gprof code.
