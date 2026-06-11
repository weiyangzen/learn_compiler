# Research: sources/binutils-gdb/include/filenames.h

Source group: `group-000482-122a132eb353`
Grouped report: `Docs/researches/groups/group-000482-122a132eb353_research.md`

## `sources/binutils-gdb/include/filenames.h`
Purpose: cross-platform filename semantics layer for path parsing and comparison. Important symbols: compile-time selection of DOS-like vs Unix-like behavior through `HAVE_DOS_BASED_FILE_SYSTEM`/`HAVE_CASE_INSENSITIVE_FILE_SYSTEM`, path macros like `HAS_DRIVE_SPEC`, `IS_DIR_SEPARATOR`, `IS_ABSOLUTE_PATH`, plus comparison/hash/equality helpers `filename_cmp`, `filename_ncmp`, `filename_hash`, `filename_eq`, `canonical_filename_eq`. Dependency: `hashtab.h` for `hashval_t`. Integration role: centralizes filesystem-dependent logic used by path canonicalization, hashtables, and duplicate suppression across host OSes. Risk: Apple is treated as case-insensitive by default here, which is a pragmatic but not universally true filesystem assumption.
