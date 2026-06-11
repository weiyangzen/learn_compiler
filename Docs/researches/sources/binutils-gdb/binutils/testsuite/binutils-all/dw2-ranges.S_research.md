# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/dw2-ranges.S

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/dw2-ranges.S`
Purpose: DWARF-2 fixture focused on `.debug_ranges` with base-address selection entries. One CU’s `DW_AT_ranges` spans two separate text regions containing `func_cu1` and `func_cu2`.

Important symbols/configuration: two text regions, one CU with `DW_AT_ranges`, a `.debug_ranges` section using `0xffffffff` base-address markers and terminating zero pair, plus abbrev entry using `DW_FORM_sec_offset`. Subprogram DIEs still carry direct `low_pc`/`high_pc`.

Integration role: validates range-list parsing and base-address semantics in DWARF consumers. It specifically exercises noncontiguous code coverage within a single CU.

Risks/study notes: manual range encoding is easy to misread; consumers must distinguish base-selection entries from ordinary range pairs correctly.
