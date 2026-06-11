# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/strip-13rel.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/strip-13rel.s`
Purpose: generic REL section fixture with configurable 32/64-bit entry width. Key symbols/config: `foo`, `.rel.text`, and `ELF64` conditional choosing `.8byte` vs `.4byte` pairs `(offset, info)`. Integration: tests strip/readelf handling of bare REL entries. Risks/study: relies on external `RELOC` macro/value.
