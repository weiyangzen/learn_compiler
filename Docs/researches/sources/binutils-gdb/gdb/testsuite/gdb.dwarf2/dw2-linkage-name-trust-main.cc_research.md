# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-linkage-name-trust-main.cc

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-linkage-name-trust-main.cc`
This C++ companion file provides real executable symbols and CU span labels for a linkage-name trust test. Important labels are `cu_text_start` and `cu_text_end`; function `f()` returns a sentinel `31173`, and `main()` calls it. Integration is with the hand-written DWARF file that describes a class `C` member function using a chosen linkage name. Study note: the source/class comment does not match the compiled function signature directly, by design.
