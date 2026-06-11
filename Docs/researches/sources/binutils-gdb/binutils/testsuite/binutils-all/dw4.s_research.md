# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/dw4.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/dw4.s`
Purpose: hand-crafted DWARF4 object with a tiny `main` body plus two globals, used to exercise debug readers more than codegen. Key symbols/config: `main`, `g_my_private_global`, `g_my_externd_global`, full `.debug_info/.debug_abbrev/.debug_aranges/.debug_ranges/.debug_macro/.debug_line/.debug_str`; the CU models GCC `-g3 -gdwarf-4` output and encodes variable locations with `DW_OP_addr`. Integration: debug-section parser coverage, especially macro tables and many predefined-macro strings. Risks/study: very offset-heavy and brittle; the large `.debug_macro`/`.debug_str` payload dominates the file, and the misspelt `g_my_externd_global` is likely intentional test data.
