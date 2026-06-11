# Research: sources/binutils-gdb/gold/testsuite/dwp_test_1.s

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/dwp_test_1.s`
Generated assembly plus extensive `.debug_*`, `.debug_* .dwo`, and COMDAT type-unit sections for `dwp_test_1.cc`. Its integration role is to provide compiler-stable DWARF/DWO input for `dwp`; the key things to study are the presence of `.debug_types.dwo`, `.debug_info.dwo`, `.debug_addr`, and repeated type units for `C1/C2/C3`, not the exact instruction stream.
