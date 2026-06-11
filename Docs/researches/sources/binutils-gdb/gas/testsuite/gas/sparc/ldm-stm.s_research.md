# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/ldm-stm.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/ldm-stm.s`
Purpose: positive coverage for `ldm*/stm*` and ASI variants across signed/unsigned/word/xword forms. Important symbols/config: many base+reg, base+imm, immediate-only, and `%asi` forms for `ldmsh/ldmuh/ldmsw/ldmux/...` and stores. Dependencies/integration: exercises parser normalization and opcode matrix for this extension. Risks/study notes: broad addressing-form coverage is the main value.
