# Research: sources/binutils-gdb/gas/testsuite/gas/z80/ez80_adl_all.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/z80/ez80_adl_all.s`
Purpose: exhaustive eZ80 ADL-mode instruction coverage plus standard Z80 subset. Important symbols/configuration: `.org 0`; adds ADL-only addressing widths, `lea/pea/in0/out0/mlt/stmix/rsmix`, index-register halves, ADL-only `ld i,hl`, `ld mb,a`, then a large standard-instruction matrix with 24-bit addresses. Dependencies/integration: major acceptance corpus for eZ80 ADL parser and encoder. Risks/study: dense but essential for distinguishing ADL extensions from plain Z80 behavior.
