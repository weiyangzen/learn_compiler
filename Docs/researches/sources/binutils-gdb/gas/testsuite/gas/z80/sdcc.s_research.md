# Research: sources/binutils-gdb/gas/testsuite/gas/z80/sdcc.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/z80/sdcc.s`
Purpose: compatibility test for SDCC-emitted Z80 syntax under `.optsdcc -mz80`. Important symbols/configuration: `.module`, `.area` sections, double-colon labels, hash-prefixed immediates, indexed syntax `5 (ix)`, local labels like `00000$`, and `_finish::`. Dependencies/integration: validates the `-sdcc` parsing mode and compiler-output compatibility. Risks/study: high-value frontend syntax testcase distinct from normal GAS style.
