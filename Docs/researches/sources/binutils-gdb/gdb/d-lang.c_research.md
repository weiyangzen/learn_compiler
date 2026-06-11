# Research: sources/binutils-gdb/gdb/d-lang.c

Source group: `group-000295-61e662afa730`
Grouped report: `Docs/researches/groups/group-000295-61e662afa730_research.md`

## `sources/binutils-gdb/gdb/d-lang.c`
Purpose: implements GDB’s D-language registration and per-architecture builtin type table. `d_main_name` recognizes D executables via minimal symbol `"D main"` even without debug info; `d_demangle` forces `DMGL_DLANG`; `d_language` overrides language hooks for filenames, parsing, symbol lookup, printing, and `"this"` naming. `build_d_types` constructs D primitive, imaginary, complex, and character types from `gdbarch` float/long-double formats, and caches them in `registry<gdbarch>` via `d_type_data`. Dependencies are GDB language core, C-style type printer, D parser/namespace/value-printer helpers, demangler, and architecture type builders. Risks/study notes: D builtin widths are hard-coded for integers but float widths come from `gdbarch`; byte/ubyte are marked `TYPE_INSTANCE_FLAG_NOTTEXT`, so text rendering behavior differs from `char`; correctness depends on the builtin list staying synchronized with `d-lang.h`/documented primitive enums elsewhere.
