# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512cd_vl.s

Source group: `group-000244-4801be109d58`
Grouped report: `Docs/researches/groups/group-000244-4801be109d58_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512cd_vl.s`
This file extends the AVX-512CD coverage to AVX-512VL forms, testing the same CD-family instructions on `xmm` and `ymm` destinations. It complements `x86-64-avx512cd.s` by checking that the assembler accepts reduced vector lengths and the corresponding compressed-displacement and broadcast rules.

Important visible content includes `vpconflictd/q`, `vplzcntd/q`, `vpbroadcastmw2d`, and `vpbroadcastmb2q`, all exercised with masked and zero-masked forms where applicable. The file heavily stresses `{1to4}`, `{1to8}`, and `{1to2}` broadcasts, plus boundary displacements matched to operand width, such as `2032/2048` for 128-bit memory and `4064/4096` for 256-bit memory. The AT&T section is followed by an Intel syntax section that preserves the same structural coverage.

Dependencies are the same `gas` EVEX parser pieces as the ZMM-only CD file, but with extra reliance on VL-specific operand-size legality. Integration-wise, this is the width-scaled companion test that helps separate “instruction supported” from “instruction supported at this vector length.”

The main risk is duplication-driven drift: because this file mirrors the CD file structurally, later edits can easily land in one and not the other. Study notes: compare this file against the non-VL CD file to see how broadcast counts and Disp8 boundaries scale with lane count; that scaling is the main encoding lesson visible here.
