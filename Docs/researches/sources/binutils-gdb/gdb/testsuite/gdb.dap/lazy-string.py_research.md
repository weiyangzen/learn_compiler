# Research: sources/binutils-gdb/gdb/testsuite/gdb.dap/lazy-string.py

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dap/lazy-string.py`
Purpose: pretty-printer for pointer values that exposes `gdb.Value.lazy_string()`. `Printer.to_string()` returns the lazy string, and `lookup_function` matches pointer types. Study note: this targets DAP string-materialization behavior, not target code.
