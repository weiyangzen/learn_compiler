# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmla.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmla.s`
Positive `vmla` coverage across signed/unsigned and generic integer types using `q,q,r`, plus predicate examples and a raw `.inst` case showing ignored bit 12 decoding as `vmla.i8`. That final literal instruction is ABI-relevant because it checks disassembler/decoder normalization, not just parser spelling.
