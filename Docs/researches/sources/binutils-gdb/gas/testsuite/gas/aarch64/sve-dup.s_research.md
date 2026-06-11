# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-dup.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-dup.s`
Positive immediate-materialization test for `dup` and `mov` into SVE vector elements. It explores signed/unsigned boundaries, wraparound encodable constants, and `lsl #8` shifted-immediate forms across `.b/.h/.s/.d`; integration-wise this validates immediate canonicalization and alias handling between `dup` and `mov`. Study note: many values are chosen to sit exactly on encoding boundaries, so this file is a good reference for what the assembler will accept verbatim.
