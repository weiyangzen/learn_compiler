# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-b16b16-sve2.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-b16b16-sve2.s`
Positive SVE2 BF16 test suite covering predicated arithmetic, unpredicated arithmetic, clamp, and lane-multiply accumulate/subtract forms. It also includes valid `movprfx` combinations to verify the assembler’s hazard rules for composable BF16 operations; integration role is broad acceptance coverage for the BF16 SVE2 surface. Study note: the file intentionally mirrors the negative matrices, so it is useful to diff with `sve-b16b16-sve2-bad-2.s`.
