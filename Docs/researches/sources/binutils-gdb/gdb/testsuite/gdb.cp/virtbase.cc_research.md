# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/virtbase.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/virtbase.cc`
Purpose: virtual-base and pointer-adjustment regression corpus. It includes multiple independent hierarchies: `mc::Base`/`ph::Middle`/`ph::Derived`, `A/B/C/D/E`-style virtual-base cases for older PRs, RTTI-related classes, and `VirtualBase`/`VirtualMiddleA`/`VirtualMiddleB`/`Virtual` for large vbase-offset tests. Integration role is virtual inheritance layout, RTTI, and `print object` behavior; study note the deliberately oversized `y[300]` is there to force nontrivial virtual-base offsets.
