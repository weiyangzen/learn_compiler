# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-bitperm.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-bitperm.s`
Positive SVE bit-permutation test for `bdep`, `bext`, and `bgrp` across `.b/.h/.s/.d`. It simply enumerates destination/source edge-register combinations to ensure all element widths are wired into the assembler and encoder. Study note: because the operand shape is uniform, this is mainly opcode table coverage rather than semantic edge testing.
