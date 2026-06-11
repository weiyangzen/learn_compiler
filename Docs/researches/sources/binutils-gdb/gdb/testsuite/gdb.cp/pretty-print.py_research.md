# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/pretty-print.py

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/pretty-print.py`
Purpose: GDB-side type-printer registration for the fake `std::string` testcase. Symbols/deps: `FilteringTypePrinter`, nested recognizer, `add_one_type_printer`, and `register_type_printers`. Role/risks/notes: matching is mostly tag-string based, with a special case stripping `__cxx11::`, so tag spelling is important.
