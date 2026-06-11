# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/insns16-lsd-unit.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/insns16-lsd-unit.s`
Purpose: raw compact encodings shared across L/S/D units, with groups `lsdmvto`, `lsdmvfr`, `lsdx1c`, and `lsdx1`. It relies on `.short` data plus sentinel words carrying extra high bits. Integration role is cross-unit compact decoder coverage; risk is shared-format ambiguity.
