# Research: sources/binutils-gdb/gas/testsuite/gas/z80/rotate.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/z80/rotate.s`
Purpose: rotate/shift opcode coverage. Important symbols/configuration: `.org 0`; includes `rlc/rrc/rl/rr/sla/sra/srl` over registers, `(hl)`, `(ix+d)`, `(iy+d)`, plus accumulator-only forms and `rld/rrd`. Dependencies/integration: tests CB/DD/FD prefixed rotate family. Risks/study: solid focused coverage.
