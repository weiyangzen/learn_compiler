# Research: sources/binutils-gdb/sim/testsuite/bfin/c_interr_nested.S

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_interr_nested.S`
- Purpose: validates nested software interrupts generated from within handlers.
- Key items: `THANDLE` raises 5, `I9HANDLE` raises 8, `I14HANDLE` raises 12, and `I11HANDLE` snapshots `R0-R4` into `I0-I3/M0`.
- Integration/risk/study: a strong nesting-order regression; final state checks prove both handler entry order and preserved snapshot state.
