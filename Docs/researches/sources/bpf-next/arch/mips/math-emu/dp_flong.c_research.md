# Research: sources/bpf-next/arch/mips/math-emu/dp_flong.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/math-emu/dp_flong.c`
Purpose: converts signed 64-bit integers to double precision. It shares the `fint` structure but includes extended normalization and sticky-right-shift logic for large magnitudes before `ieee754dp_format()`. Risk: edge handling for `INT64_MIN` and rounding space is hand-rolled.
