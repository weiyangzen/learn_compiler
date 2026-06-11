# Research: sources/binutils-gdb/gdb/macrotab.c

Source group: `group-000328-2ac3932cdb7a`
Grouped report: `Docs/researches/groups/group-000328-2ac3932cdb7a_research.md`

## `sources/binutils-gdb/gdb/macrotab.c`
- Purpose: implements GDB’s per-compilation-unit macro database, including include-tree tracking, macro definition lifetime/scope, lookup, iteration, and special macro fixups (`__FILE__`, `__LINE__`).
- Important symbols: `struct macro_table` owns allocation strategy (`obstack`, `gdb::bcache`), source tree root, `compunit_symtab`, redefinition policy, and a `splay_tree definitions`; `struct macro_key` indexes definitions by macro name plus logical source position.
- Core logic: `compare_locations` orders positions across nested includes as if source were fully preprocessed; `find_definition` uses exact/predecessor splay-tree lookup plus end-scope checks; `macro_define_internal` inserts scoped definitions; `macro_undef` either removes same-point definitions or sets scope end.
- Dependencies: `splay-tree.h` for ordered storage, `bcache.h`/`gdb_obstack.h` for memory sharing, `complaints.h` for bad debug-info diagnostics, `macroexp.h` for `macro_stringify`, `pathstuff.h`/`filenames.h`/`symtab.h` for source path resolution.
- Integration role: this is the backing store used by GDB macro expansion / lookup features when consuming DWARF macro info; `macro_source_fullname` ties macro filenames to compilation directory from `compunit_symtab`.
- Risks: obstack/bcache-backed deletions intentionally leak; `check_for_redefinition` compares function-like args by pointer identity after caching, which assumes canonical cached strings; `fixup_definition` mutates returned definition objects and reuses one static buffer, so special-macro replacements are transient and not thread-safe.
- Study notes: follow lifecycle from `new_macro_table` → `macro_set_main`/`macro_include` → `macro_define_*`/`macro_undef` → `macro_lookup_definition`; the subtle part is logical ordering across include ancestry, not plain filename/line comparison.
