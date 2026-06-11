# Research: sources/binutils-gdb/sim/testsuite/bfin/vec-abs.S

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/vec-abs.S`
Non-saturating vector absolute-value case: input `0x1234cdef` should become `0x12343211`, with `_AZ|_AN|_V|_V_COPY` cleared and the listed “unaffected” bits preserved. Study this alongside the saturating variants to separate normal-lane negation behavior from overflow/saturation cases.
