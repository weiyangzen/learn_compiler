# Research: sources/binutils-gdb/sim/testsuite/bfin/ashift_flags.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/ashift_flags.s`
Purpose: Tests `ASTAT` flag outcomes for scalar and accumulator `ASHIFT`. Key items: preloaded data block `data0`, scalar saturated shifts, accumulator `A0`/`A1 = ASHIFT ...`, and expected `V/VS/AN` or `AV*` behavior. Integration role: complements `ashift.s` by focusing on flags. Risks/study notes: `data0` is laid out as words but consumed as register loads, so endianness/layout matters.
