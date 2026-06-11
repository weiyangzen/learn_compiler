# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/frame-view.py

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/frame-view.py`
Purpose: registers GDB pretty printers for `struct type_1` and `struct type_2` that call back into the inferior during formatting. Key symbols/config: `Printer1`, `Printer2`, `lookup_function`, append to `gdb.pretty_printers`. Dependencies/integration: requires symbols from `frame-view.c`, specifically `called_from_pretty_printer()`. Risks/study notes: printing has side effects in the debugger sense; failures here likely expose frame-selection bugs rather than Python issues.
