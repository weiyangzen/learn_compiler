# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/strip-14rel.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/strip-14rel.s`
Purpose: REL fixture with relocation info containing both a mask/prefix and `RELOC`. Key symbols/config: 64-bit path stores `0x000ffff000000000 + RELOC`; 32-bit path uses `.dc.l 0x0ffff000 + RELOC` because some targets have 16-bit `.dc.a`. Integration: cross-target regression for strip logic over nontrivial info fields. Risks/study: comments explain why `.dc.l` is mandatory on some small-address targets.
