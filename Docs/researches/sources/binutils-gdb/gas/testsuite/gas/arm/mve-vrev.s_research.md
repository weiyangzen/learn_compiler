# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vrev.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vrev.s`
Positive reverse-lane coverage using broad `q` combinations for `vrev16.8`, `vrev32.{8,16}`, and destination-aware `vrev64.{8,16,32}`, plus predicate examples. The split macro structure shows that `vrev64` has destination/source overlap constraints.
