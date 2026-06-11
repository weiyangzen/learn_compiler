# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/pretty-print.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/pretty-print.cc`
Purpose: handcrafted fake-`std::string` ABI surface for pretty-printer tests. Symbols/deps: minimal `std` namespace with `allocator`, `allocator_traits`, `basic_string`, `__alloc_traits`, global `bar[]`, and `std::string foo = bar`. Role/risks/notes: this avoids depending on real libstdc++; the class layout is intentionally just enough for the printer.
