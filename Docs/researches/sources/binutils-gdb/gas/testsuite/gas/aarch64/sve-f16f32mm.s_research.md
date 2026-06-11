# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-f16f32mm.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-f16f32mm.s`
Positive matrix multiply test for `fmmla` from FP16 inputs to FP32 outputs. It covers plain usage and valid `movprfx` combinations on edge registers, so it exercises both mnemonic support and prefix legality for the FP16-to-FP32 matrix extension. Study note: the split into `a:` and `b:` blocks cleanly separates raw encodings from prefixed forms.
