# Research: sources/binutils-gdb/sim/testsuite/bfin/vec-neg.S

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/vec-neg.S`
Normal vector negate case: `0x1234cdef` becomes `0xedcc3211`, `_AN` set, `_AZ|_V|_V_COPY|_AC0|_AC0_COPY|_AC1` clear, and other status bits preserved. This complements the saturating neg tests and gives a readable non-edge-case flag baseline.
