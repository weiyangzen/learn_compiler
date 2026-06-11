# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-cp-infcall-ref-static-main.c

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-cp-infcall-ref-static-main.c`
This C companion file supplies real text symbols and call ranges for a later hand-written C++ DWARF overlay. Important labels are `cu_text_start`, `f_start`, `f_end`, and `cu_text_end`, with `f()` and `main()` providing executable anchors. Its dependency is the paired assembly DWARF file that describes a class `C` and static member semantics not present in the source. Study note: the body is intentionally empty because the debugger test cares about addressable code locations, not language semantics emitted by the compiler.
