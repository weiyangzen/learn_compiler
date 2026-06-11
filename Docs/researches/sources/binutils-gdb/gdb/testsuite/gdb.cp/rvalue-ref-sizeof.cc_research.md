# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/rvalue-ref-sizeof.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/rvalue-ref-sizeof.cc`
Purpose: verifies `sizeof` results for rvalue references across primitives, arrays, class, union, enum, and pointer forms. The macro `T(N)` generates object, rvalue reference, pointer, pointer rvalue reference, and recorded sizes for each type; dependency is `<utility>`. Study note: this is compact but ABI-relevant because reference `sizeof` behavior must match underlying type rules in debug evaluation.
