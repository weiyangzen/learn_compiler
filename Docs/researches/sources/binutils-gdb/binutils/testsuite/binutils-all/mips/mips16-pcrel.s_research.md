# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/mips/mips16-pcrel.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/mips/mips16-pcrel.s`
Purpose: MIPS16 PC-relative addressing regression across straight-line code, `jal`, `jalx`, `jr`, `jalr`, `jrc`, and `jalrc`. Key symbols/config: `.set noautoextend`, large `.align 12`, repeated `addiu/lw/daddiu/ld ... ($pc)` patterns inside labeled blocks `foo0`..`fooa`, and some raw `.half` return/jump forms. Integration: tests disassembly and relocation interpretation of PC-relative MIPS16 instructions in many branch-delay contexts. Risks/study: layout-sensitive; the large alignments are essential to keep offsets in the intended range.
