# Research: sources/binutils-gdb/gdb/python/py-gdb-readline.c

Source group: `group-000342-c848eacd53b2`
Grouped report: `Docs/researches/groups/group-000342-c848eacd53b2_research.md`

## `sources/binutils-gdb/gdb/python/py-gdb-readline.c`
- Purpose: installs a GDB-managed readline callback for Python interactive input and disables Python’s `readline` module import to avoid non-reentrant conflicts.
- Important symbols: `gdbpy_readline_wrapper` forwards to `command_line_input`, maps EOF to an empty allocated string, appends newline for Python, and converts GDB exceptions to Python errors; `gdbpy_initialize_gdb_readline` injects a `MetaPathFinder` that blocks `readline` imports and then sets `PyOS_ReadlineFunctionPointer`.
- Dependencies: GDB top-level CLI input (`command_line_input`), Python runtime hooks, and Python exception/GIL helpers.
- Integration role: protects the embedded Python REPL and `raw_input`-style flows from conflicting with GDB’s own readline ownership.
- Risks: this relies on import-order assumptions (`sys.meta_path.insert(2, ...)`); exception handling is subtle because the callback runs without the GIL; behavior intentionally diverges from stock Python `readline`.
- Study notes: the embedded Python code string is part of the functional design, not just setup noise.
