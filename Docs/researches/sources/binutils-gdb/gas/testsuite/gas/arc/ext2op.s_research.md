# Research: sources/binutils-gdb/gas/testsuite/gas/arc/ext2op.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/ext2op.s`
Purpose: custom extension-style 2-operand instruction syntax coverage using `dsp_fp_sqrt`. Important symbols/config: registers, shimm/limm immediates, symbol operand, `.f` forms. Dependencies: extension opcode operand parser. Integration role: checks generic 2-op operand machinery used by ARC extension mnemonics. Risks/study: compare with `ext3op.s`, `extb.s`, `extw.s`.
