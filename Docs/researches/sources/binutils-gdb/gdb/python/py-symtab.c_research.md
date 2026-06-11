# Research: sources/binutils-gdb/gdb/python/py-symtab.c

Source group: `group-000343-dfa7057d092c`
Grouped report: `Docs/researches/groups/group-000343-dfa7057d092c_research.md`

## `sources/binutils-gdb/gdb/python/py-symtab.c`
- Purpose: exposes `gdb.Symtab` and `gdb.Symtab_and_line`, including source-file metadata, blocks, line tables, and source text extraction.
- Important symbols: `symtab_object` and `sal_object`; registries `stpy_registry` and `salpy_registry` memoize/invalidate wrappers by objfile; `stpy_source_lines` reads cached source lines with optional styling control; SAL getters expose `pc`, `last`, `line`, `symtab`.
- Dependencies: symtab/source/block APIs, source cache, objfile wrappers, line table wrappers, style state (`source_styling`), Python registries.
- Integration role: provides the source-oriented side of Python debugging APIs, and is heavily used by other wrappers that translate PCs into source locations.
- Risks: `sal_object` owns a heap copy of `symtab_and_line`, so invalidation is manual and tied to objfile lifecycle; `source_lines` validates ranges carefully but depends on source cache availability and current styling mode; some SALs may have `symtab == nullptr`.
- Study notes: `symtab_to_symtab_object` memoizes only non-null symtabs; `source_lines` returns `None` when source cannot be read, not an empty tuple; SAL stringification falls back to `"<unknown>"` when no symtab is attached.
