# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-across.s

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-across.s`
- Purpose: positive test for Advanced SIMD “across lanes” reductions.
- Important symbols/configuration: macro `asimdall`; sweeps `saddlv`, `uaddlv`, `smaxv`, `umaxv`, `sminv`, `uminv`, `addv`, `fmaxnmv`, `fminnmv`, `fmaxv`, `fminv` across legal lane shapes.
- Dependencies: AArch64 AdvSIMD parser for reduction op/element-type combinations.
- Integration role: validates accepted destination scalar classes and vector lane widths.
- Risks: only legal forms are present; invalid shape rejection is covered elsewhere if at all.
- Study notes: concise example of using `.irp` to encode opcode/type cross-products.
