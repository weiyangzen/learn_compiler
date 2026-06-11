# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/readelf-debug-str-offsets-dw4.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/readelf-debug-str-offsets-dw4.s`
Purpose: DWO-string-offsets fixture for macro decoding. Key symbols/config: `.debug_str.dwo` strings `FIRST`/`SECOND`, `.debug_str_offsets.dwo` with offsets `0` and `6`, and `.debug_macro.dwo` version 4 using “define macro strx” referencing entry 0. Integration: tests readelf’s ability to resolve `strx`-style macro references in DWO context. Risks/study: compact but very version/form specific.
