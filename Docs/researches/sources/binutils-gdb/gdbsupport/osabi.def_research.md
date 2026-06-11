# Research: sources/binutils-gdb/gdbsupport/osabi.def

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/osabi.def`
Purpose: single source of truth for known OS ABI names and optional target-triplet regexes via X-macro expansion.

Key symbols: `GDB_OSABI_DEF_FIRST`, repeated `GDB_OSABI_DEF`, `GDB_OSABI_DEF_LAST`; entries like `LINUX`, `DARWIN`, `WINDOWS`, `INVALID`.

Dependencies/integration: consumed by both `osabi.h` and `osabi.cc`; comments note emitted names cannot change because gdbserver transmits them.

Risks/study notes: ordering is semantically significant because enum values and table indices are coupled.
