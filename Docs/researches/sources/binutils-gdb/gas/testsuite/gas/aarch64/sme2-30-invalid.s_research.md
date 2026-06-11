# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-30-invalid.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-30-invalid.s`
Negative test for SME2 `uzp` tuple forms. It deliberately breaks destination tuple size/alignment, mixed element widths, malformed aggregate syntax, and invalid contiguous/strided ranges so GAS should reject the source. Study note: this file documents the structural invariants for `uzp` better than prose would, especially the legal pair/quad register grouping rules.
