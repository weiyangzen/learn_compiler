# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/fission-reread.S

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/fission-reread.S`
Manually edited split-DWARF C++ testcase for bug 13961-style reread behavior, with both `.debug_types.dwo` and `.debug_info.dwo` plus skeleton `.debug_types`/`.debug_info`. Critical symbols are the type-unit `foo`, global `baz`, and the intentionally inserted early `DW_AT_specification` DIEs that forward-reference later definitions; `.debug_addr` supplies addresses. Integration role is exercising GDB’s re-read path when fission data contains forward references/specifications, and the main risk is extreme dependence on exact DIE ordering and ref forms.
