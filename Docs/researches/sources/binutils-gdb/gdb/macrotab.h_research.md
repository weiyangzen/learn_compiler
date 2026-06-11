# Research: sources/binutils-gdb/gdb/macrotab.h

Source group: `group-000328-2ac3932cdb7a`
Grouped report: `Docs/researches/groups/group-000328-2ac3932cdb7a_research.md`

## `sources/binutils-gdb/gdb/macrotab.h`
- Purpose: public interface and data model for macro tables and include-tree source locations.
- Important symbols: opaque `macro_table`; concrete `macro_source_file` include-tree nodes; `macro_definition` storing kind, argc/argv or special-kind discriminator, and replacement text; enums `macro_kind` and `macro_special_kind`.
- API surface: construction/destruction (`new_macro_table`, `free_macro_table`), source tree setup (`macro_set_main`, `macro_include`, `macro_lookup_inclusion`), macro mutation (`macro_define_object`, `macro_define_function`, `macro_define_special`, `macro_undef`), lookup/iteration (`macro_lookup_definition`, `macro_definition_location`, `macro_for_each`, `macro_for_each_in_scope`).
- Dependencies: `gdbsupport/function-view.h` for callback transport; forward declarations for `obstack`, `compunit_symtab`, `gdb::bcache`.
- Integration role: establishes the contract used by macro readers and macro-aware commands; the comments explain why macro locations must preserve include chains instead of collapsing to filename+line.
- Risks: header documents that `free_macro_table` is invalid for obstack/bcache-backed tables; `macro_definition::replacement` for special macros is only valid until next special-macro access; line `-1` is a meaningful “end of file” sentinel for lookups.
- Study notes: the long header comment is architectural context; it explains why `macro_source_file` instances are per-inclusion, not per-physical-file.
