# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/locview-2.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/locview-2.s`
Purpose: DWARF5-era locview variant using `.debug_loclists` and newer forms. Key symbols/config: same visible source/view stream and variables as `locview-1.s`, but the CU is DWARF5 and loclists use `DW_LLE_base_address`, `DW_LLE_offset_pair`, plus an experimental `DW_LLE_view_pair` encoded as opcode `0x9` for `l`. Integration: tests transition from old `.debug_loc` to `.debug_loclists` while retaining GNU view concepts. Risks/study: `DW_LLE_view_pair` is explicitly “extension proposed for DWARF6”, so parser support is intentionally non-portable.
