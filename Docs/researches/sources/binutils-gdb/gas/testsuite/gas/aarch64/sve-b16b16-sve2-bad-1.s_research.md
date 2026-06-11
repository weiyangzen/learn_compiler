# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-b16b16-sve2-bad-1.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-b16b16-sve2-bad-1.s`
Short negative test for SVE2 BF16 operations, mostly illegal predication/movprfx interactions and bad scalar-lane indices for `bfmla`/`bfmls`. It is a focused sanity check that these mnemonics are not accepted under unsupported forms. Study note: the movprfx-related failures matter because those hazards are easy to miss in pure syntax testing.
