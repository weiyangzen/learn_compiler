# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/fission-loclists.S

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/fission-loclists.S`
Another split-DWARF assembly testcase, this time with a global `volatile v`, `foo`, and `main`, constructed to validate `.debug_loc.dwo` evaluation against GNU fission metadata. The key configuration is the skeleton CU’s intentionally non-zero `DW_AT_low_pc` plus `DW_AT_ranges`/`DW_AT_GNU_ranges_base`, while `LLST0`/`LLST1` describe parameter locations and a `DW_TAG_GNU_call_site` models the call to `foo`. Integration role is to ensure GDB does not misbase location lists using the skeleton CU low PC; risk is that tiny hand edits to range bases or addr indexes silently invalidate the test’s premise.
