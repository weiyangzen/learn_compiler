# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-bfloat-movprfx.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-bfloat-movprfx.s`
Targeted test for `movprfx` interaction with SVE BF16 instructions (`bfdot`, `bfmmla`, `bfmlalb`, `bfmlalt`, `bfcvt`). It covers both unpredicated and predicated `movprfx` prefixes to ensure the assembler accepts the architecturally legal pairings. Study note: this file is about instruction sequencing legality, not operand-range coverage.
