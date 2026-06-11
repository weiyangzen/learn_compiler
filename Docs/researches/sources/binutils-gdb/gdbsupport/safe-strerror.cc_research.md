# Research: sources/binutils-gdb/gdbsupport/safe-strerror.cc

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/safe-strerror.cc`
Purpose: thread-safe `strerror` wrapper that handles GNU and XSI `strerror_r` variants.

Key symbols: overloaded `select_strerror_r` for `int` and `char*` returns; `safe_strerror(int errnum)` with `thread_local char buf[1024]`.

Dependencies/integration: used from common utility code, including IPA where gnulib is unavailable.

Risks/study notes: fallback string for undocumented errno values is synthesized locally; thread-local storage avoids global races.
