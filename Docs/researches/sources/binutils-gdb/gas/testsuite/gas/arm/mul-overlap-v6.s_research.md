# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mul-overlap-v6.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mul-overlap-v6.s`
Small ARMv6T2 acceptance test for multiply destination/source overlap, enabled by `.arch armv6t2`; `foo` exercises `mul`, `mla`, and `mls` then returns with `bx lr`. It isolates architecture-gated overlap rules, so study it against the non-v6 sibling to see where GAS should start accepting `mls`.
