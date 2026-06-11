# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_h_ibml.s

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_h_ibml.s`
Purpose: tests high-half writes on I/L/B/M register classes, then copies them into D regs for checking. Important symbols are `I0-I3`, `L0-L3`, `B0-B3`, `M0-M3`; integration role is validating special-register halfword writes, and the study point is that moves from these register files should expose the composed 32-bit value unchanged.
