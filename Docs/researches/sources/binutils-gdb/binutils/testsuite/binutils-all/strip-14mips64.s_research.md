# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/strip-14mips64.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/strip-14mips64.s`
Purpose: MIPS64-specific relocation-info edge case with nonzero addend and crafted info bits. Key symbols/config: `.rela.text` entries using `.dc.l 0x000ffff0`, trailing `RELOC` byte, and addend `1`. Integration: likely targets strip behavior around MIPS64 relocation-info packing. Risks/study: manual field assembly makes the intended bit pattern opaque without target knowledge.
