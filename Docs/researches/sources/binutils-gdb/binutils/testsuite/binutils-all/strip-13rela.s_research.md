# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/strip-13rela.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/strip-13rela.s`
Purpose: generic RELA counterpart to `strip-13rel.s`. Key symbols/config: `foo`, `.rela.text`, and 32/64-bit conditional layouts `(offset, info, addend)`. Integration: tests tool handling of RELA entry widths and addends. Risks/study: like the REL file, `RELOC` is external test configuration.
