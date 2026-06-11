# Research: sources/binutils-gdb/gas/testsuite/gas/m68hc11/opers12.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68hc11/opers12.s`
Purpose: comprehensive HC12 operand-mode test. Important symbols/config: indexed indirect `[12,x]`, pre/post inc/dec, two-register indexing (`a,x`, `d,y`), `movb/movw` operand mixes, `trap`, post-index relocation examples, and constants like `titi`, `toto`, `min5b`. Dependencies/integration: likely central for verifying HC12 addressing parser and relaxation. Risks/study notes: comments annotate operand classes; follow them closely.
