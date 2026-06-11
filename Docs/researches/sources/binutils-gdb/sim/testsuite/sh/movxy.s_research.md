# Research: sources/binutils-gdb/sim/testsuite/sh/movxy.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/movxy.s`
Purpose: very broad SH-DSP test for `movx`/`movy` word/long transfers, addressing variants, paired issue (`movx || movy`), and alternate source/destination register classes (`x`, `y`, `a`, `m`). Important symbols are the initial simple functional checks, then the huge opcode-coverage blocks annotated with expected `.word` encodings. Risk: this file is more of an instruction-space conformance suite than a readable semantic test, so debugging requires mapping exact form families.
