# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/member-ptr-forwardref.S

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/member-ptr-forwardref.S`
Handwritten C++ DWARF testcase for member-function-pointer forward references: it defines globals `fp` and `c` plus DIEs where an anonymous structure representing the GCC member-pointer layout (`__pfn`, `__delta`) appears before class `C`. The critical dependency is GDB’s GCC-specific `quirk_gcc_member_function_pointer` logic, exercised through a forward reference from `__pfn` into `C` and back from `C::fp`. Risk is very high brittleness because DIE ordering, offsets, and legacy DWARF3/GCC assumptions are the test.
