# Research: sources/binutils-gdb/gas/testsuite/gas/i386/notrack.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/notrack.s`
Purpose: positive 32-bit `notrack` prefix coverage, including combinations with `bnd`, register-indirect and memory-indirect calls/jumps, and raw-prefix edge cases. Important symbols/config: `_start`, AT&T/Intel syntax, final raw `.byte 0x66` case; integration role: validates prefix ordering and acceptance for CET-related `notrack`; risks/study notes: compare prefix order permutations carefully, because that is the main test surface.
