# Research: sources/binutils-gdb/gas/testsuite/gas/mips/relax-swap1.s

Source group: `group-000261-ba8496208b12`
Grouped report: `Docs/researches/groups/group-000261-ba8496208b12_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/relax-swap1.s`
Branch relaxation with delay-slot swapping: `foo` contains many `b/beq/bc1t/jr/jalr` cases paired with movable and nonmovable preceding instructions, mode toggles, and long padding to `bar`; it validates swap safety heuristics and hazard exclusions.
