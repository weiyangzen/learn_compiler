# Research: sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-empty-3.s

Source group: `group-000222-0d4e57bd08f1`
Grouped report: `Docs/researches/groups/group-000222-0d4e57bd08f1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-empty-3.s`
Another skip test packing multiple valid DWARF items into one `.cfi_escape`. The key point is that opaque multi-item escapes are treated conservatively and cause no SFrame FDE.
