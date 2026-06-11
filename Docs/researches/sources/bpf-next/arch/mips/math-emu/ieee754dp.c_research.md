# Research: sources/bpf-next/arch/mips/math-emu/ieee754dp.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/ieee754dp.c`
- Purpose: common double-precision helpers for classification, signaling-NaN quieting, rounding, and final result formatting.
- Important symbols: `ieee754dp_class()`, `ieee754dp_nanxcpt()`, `ieee754dp_format()`, private `ieee754dp_get_rounding()`.
- Dependencies/integration: built on `EXPLODEXDP`, `builddp()`, CSR rounding/denormal flags, and exception setters from `ieee754int.h`.
- Risks: `assert` is compiled out in headers, so invariants are documentary only. `ieee754dp_format()` is central: underflow/overflow, gradual denormals, inexact, and `nod` flushing all converge here.
- Study notes: most DP arithmetic operators likely normalize an intermediate and delegate final packing to `ieee754dp_format()`.
