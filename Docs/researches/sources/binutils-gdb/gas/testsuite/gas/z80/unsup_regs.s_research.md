# Research: sources/binutils-gdb/gas/testsuite/gas/z80/unsup_regs.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/z80/unsup_regs.s`
Purpose: conditional coverage for optional/unsupported register features. Important symbols/configuration: `.ifdef NO_XYHL/NO_REG_F/NO_INDEX/NO_REG_R/NO_REG_I`, `.ifndef EZ80`, `.assume ADL=1/0`, labels named after registers. Dependencies/integration: tests conditional assembly paths for targets lacking certain register classes or modes. Risks/study: behavior depends heavily on predefines; useful for portability boundary checks.
