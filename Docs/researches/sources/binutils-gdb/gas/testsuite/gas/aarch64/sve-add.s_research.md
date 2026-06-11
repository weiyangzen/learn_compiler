# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-add.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-add.s`
Positive SVE immediate test for vector `add`/`sub` across `.b/.h/.s/.d`. It systematically walks immediate boundaries, sign-extension behavior, and optional `lsl #8` forms to validate immediate-range encoding rules for each element width; this is core operand-range coverage for SVE integer ALU immediates. Study note: the halfword section is the richest because it exercises both plain and shifted immediates around wraparound limits.
