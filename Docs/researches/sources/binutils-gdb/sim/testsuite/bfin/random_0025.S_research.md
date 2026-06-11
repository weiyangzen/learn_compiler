# Research: sources/binutils-gdb/sim/testsuite/bfin/random_0025.S

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/random_0025.S`
- Purpose/integration: large right-shift and vector-right-shift regression, mostly around large counts and sign propagation.
- Key mechanics: covers scalar halfword `>>>`, vector `>>> (V)`, and resulting `_AN/_AZ/_V` patterns.
- Risks/study notes: this is the mirror image of the large-left-shift suites and good for count-mask debugging.
