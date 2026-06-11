# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/strip-15mips64.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/strip-15mips64.s`
Purpose: MIPS64 RELA fixture with a small nonzero addend `0x55aa` and zeroed info prefix. Key symbols/config: manual `.rela.text` entry fields including `RELOC` byte and addend `0x55aa`. Integration: complements strip-14 by varying the encoded addend rather than the info mask. Risks/study: again target-specific packing is manual.
