# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/dw5.S

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/dw5.S`
Purpose: broad DWARF5 coverage fixture with dummy code, globals, call-site metadata, loclists, rnglists, and line tables. Key symbols/config: functions `func` and `main`, globals `xvar/yvar/pvar`, many base-type DIEs, `DW_TAG_call_site` and `DW_TAG_call_site_parameter`, `.debug_loclists`, `.debug_rnglists`, `.debug_line_str`, and DWARF5 abbrev forms including `implicit_const`. Integration: end-to-end parser/disassembler coverage for modern DWARF5 sections and forms. Risks/study: code bytes are synthetic `.dc.b 0`, addresses are hard-coded placeholders, and correctness depends on internal cross-section offsets staying exact.
