# Research: sources/binutils-gdb/gdb/testsuite/gdb.dap/assign.py

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dap/assign.py`
Purpose: GDB Python pretty-printer for [`assign.c`](/home/sansha/Github/learn_compiler/sources/binutils-gdb/gdb/testsuite/gdb.dap/assign.c). `EmptyPrinter` returns only `"empty"`, `FullPrinter` returns `"full"` and intentionally yields duplicate `"datum"` child names to test DAP child renaming, and `lookup_function` dispatches on `special_type`. Integration role is debugger-side data-model behavior, not program execution.
