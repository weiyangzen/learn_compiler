# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_4fmaps.s

Source group: `group-000241-b53fe887e509`
Grouped report: `Docs/researches/groups/group-000241-b53fe887e509_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_4fmaps.s`
- Purpose: positive coverage for AVX512_4FMAPS instructions in 64-bit mode.
- Important symbols/config: `_start:` and later `.intel_syntax noprefix`; tests `v4fmaddps`, `v4fnmaddps`, `v4fmaddss`, `v4fnmaddss` with masks, zeroing, large displacements, and Disp8 boundary cases.
- Dependencies: requires GAS support for AVX512 masking syntax, EVEX compressed displacement handling, memory-only third operands, and both AT&T/Intel dialects.
- Integration role: acceptance/regression test for the 4FMAPS extension and its special memory operand width (`XMMWORD PTR` in Intel syntax despite ZMM/XMM register destinations).
- Risks: only positive forms are present; special register-group invalid cases are split to the warning file, so reading both is necessary for full behavior.
- Study notes: the explicit `0x7f0/0x800/-0x800/-0x810` cases are there to probe compressed-disp encoding boundaries, not algorithmic behavior.
