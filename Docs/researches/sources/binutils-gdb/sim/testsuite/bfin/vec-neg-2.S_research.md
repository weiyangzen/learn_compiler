# Research: sources/binutils-gdb/sim/testsuite/bfin/vec-neg-2.S

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/vec-neg-2.S`
Vector negate regression for low lane `0x8000`, expecting saturating `0x7fff` and a distinct ASTAT signature: `_AZ|_V|_V_COPY|_VS|_AC1` set, `_AN|_AC0|_AC0_COPY` clear. It is useful for checking carry/auxiliary-carry effects in vector negation, not just the numeric result.
