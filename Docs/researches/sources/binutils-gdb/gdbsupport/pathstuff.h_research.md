# Research: sources/binutils-gdb/gdbsupport/pathstuff.h

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/pathstuff.h`
Purpose: public API for path utilities and standard directory discovery.

Key symbols: declarations matching `pathstuff.cc`, overloads of `gdb_abspath`, variadic `path_join`, `current_directory`.

Dependencies/integration: uses `byte-vector.h`, `array-view.h`, POSIX headers, and path macros from other GDB headers.

Risks/study notes: `gdb_abspath` uses `current_directory`, not necessarily process CWD; `path_join` statically requires at least two components; config-file helper intentionally strips a leading dot when mapping into XDG-style config directories.
