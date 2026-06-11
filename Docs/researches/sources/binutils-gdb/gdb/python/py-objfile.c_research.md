# Research: sources/binutils-gdb/gdb/python/py-objfile.c

Source group: `group-000342-c848eacd53b2`
Grouped report: `Docs/researches/groups/group-000342-c848eacd53b2_research.md`

## `sources/binutils-gdb/gdb/python/py-objfile.c`
- Purpose: implements `gdb.Objfile`, including metadata access, search helpers, per-objfile extension registries, and singleton wrapper management.
- Important symbols: `objfile_object` stores raw `objfile*` plus Python containers for `printers`, `frame_filters`, `frame_unwinders`, `type_printers`, and `xmethods`; `objfile_to_objfile_object` maintains one wrapper per objfile via registry; getters expose filename/username/owner/build-id/progspace/is-file; methods include `add_separate_debug_file`, `lookup_global_symbol`, `lookup_static_symbol`; global `gdbpy_lookup_objfile` searches current program-space objfiles by filename or build-id.
- Dependencies: objfile/symfile/build-id/symbol search APIs, progspace and inferior context, dict-wrapper support, and the generic Python conversion layer.
- Integration role: root attachment point for many Python extensions that are scoped to a specific object file, especially pretty-printers and frame filters.
- Risks: validity is pointer-based and objfiles can disappear asynchronously; build-id lookup excludes separate debug objfiles and requires strict hex formatting; container attributes are mutable and type-checked only at assignment time.
- Study notes: the file doubles as both metadata wrapper and extension registry; the singleton-per-objfile pattern mirrors `py-inferior.c`.
