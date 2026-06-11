# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/dwo.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/dwo.s`
Purpose: test separate-DWARF object link metadata, including both standard DWARF5-style and GNU-style DWO references. Key symbols/config: local `.debug_str` strings, two CUs in `.debug_info`, abbrev 1 using `DW_AT_dwo_name` + `DW_AT_comp_dir`, abbrev 2 using `DW_AT_GNU_dwo_name`, `DW_AT_comp_dir`, and `DW_AT_GNU_dwo_id`. Integration: feeds readelf/objdump paths that discover linked `.dwo` metadata and repeated `.debug_str` dumping. Risks/study: hard-coded offsets and mixed standard/GNU forms are intentional; the alignment padding avoids accidental extra CUs on strict targets.
