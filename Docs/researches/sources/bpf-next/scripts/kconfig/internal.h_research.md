# Research: sources/bpf-next/scripts/kconfig/internal.h

Source group: `group-004188-4070d1a51504`
Grouped report: `Docs/researches/groups/group-004188-4070d1a51504_research.md`

## `sources/bpf-next/scripts/kconfig/internal.h`
Purpose: internal shared header for Kconfig core implementation files. Important contents are hashtable size constants, external declarations for `sym_hashtable` and `expr_hashtable`, the `for_all_symbols` macro, and parser-global state declarations like `current_menu`, `current_entry`, `cur_filename`, and `cur_lineno`. It depends on `hashtable.h`. Integration role: connects symbol/expression storage and parser state across implementation units. Study note: this is intentionally not a public frontend API; it exposes global internals needed by core source files.
