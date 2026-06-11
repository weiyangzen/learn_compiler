# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-bfscale-bad.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-bfscale-bad.s`
Negative test for `bfscale` and SME2 tuple `bfmul` forms. It rejects wrong predicate modes, mismatched tuple sizes, untied tuple groups, illegal tuple widths, and invalid scalar source registers. Study note: the file is useful because `bfscale` and tuple `bfmul` have similar-looking syntax but different tying constraints.
