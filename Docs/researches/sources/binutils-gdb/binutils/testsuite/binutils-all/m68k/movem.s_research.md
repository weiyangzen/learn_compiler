# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/m68k/movem.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/m68k/movem.s`
Purpose: m68k `movem` encode/decode fixture for predecrement vs direct stack addressing. Key symbols/config: `movem.l %d0-%d3,-(%sp)` and `movem.l %d0-%d3,(%sp)`. Integration: checks register-mask formatting and addressing-mode differences. Risks/study: directionality and stack syntax are the main edge cases.
