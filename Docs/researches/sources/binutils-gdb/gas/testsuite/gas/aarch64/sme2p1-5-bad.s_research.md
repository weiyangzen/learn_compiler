# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-5-bad.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-5-bad.s`
Negative SME2.1 test for `zero` on ZA array slices. It probes bad widths, illegal row selectors, malformed range syntax, unsupported `vgx` multipliers, and invalid span lengths for single-, double-, and quad-vector zeroing. Study note: the invalid range shapes make the allowed ZA slice granularities explicit.
