# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-fexpa.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-fexpa.s`
Minimal positive test for `fexpa` over `.h/.s/.d` element widths with edge registers. Its integration role is straightforward assembler/encoder coverage for the exponential-approximation instruction across supported widths. Study note: because source and destination widths are tied, the interesting part is width availability rather than operand-shape variation.
