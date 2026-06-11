# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-fp8-fail.s

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-fp8-fail.s`
- Purpose: negative test for AArch64 FP8/vector instructions.
- Important symbols/configuration: macros `cvrt_lowerhalf` and `cvrt_upperhalf` generate invalid destination/source shape combinations; also covers illegal `fscale`, `fcvtn`, and `fcvtn2` forms.
- Dependencies: parser/feature support for FP8 mnemonics and operand validation.
- Integration role: guards the front end against accepting wrong lane counts, widths, or operand shapes for newly added FP8 instructions.
- Risks: comments identify the single valid form inside invalid groups; harness must distinguish those cases correctly if reused.
- Study notes: the file is organized around semantic instruction classes rather than raw mnemonics.
