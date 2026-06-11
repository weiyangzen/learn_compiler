# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/order.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/order.s`
Purpose: data-directive ordering and endianness test using `.msb`/`.lsb`, integer/floating constants, repeated section switches, and symbol references to `foo#`. Dependencies/integration: stresses GAS section-state tracking and byte-order handling across `.foo` and `.bar`. Risks/study notes: commented-out `data16` suggests either unsupported or intentionally skipped coverage; the value is in whether endian mode persists or resets correctly across section changes.
