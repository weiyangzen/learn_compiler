# Research: sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh3e.s

Source group: `group-000266-33c6b0a9396e`
Grouped report: `Docs/researches/groups/group-000266-33c6b0a9396e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh3e.s`
- Purpose: generated acceptance test for `sh3e`, combining SH3 core/system instructions with the SH floating-point subset inherited from `sh2e` and `sh2a-or-sh3e`.
- Important symbols/configuration: `.section .text`, label `sh3e:`, no new instructions introduced locally, but many inherited FP ops appear: `fadd`, `fdiv`, `fmov`, `fabs`, `fsqrt`, `fmac`, `ftrc`, plus `FPUL`/`FPSCR` register transfers.
- Dependencies: generated from opcode metadata; depends on assembler support for mixed integer/system and FP operand classes reflected in comment metadata like `F_REG_N`, `FPUL_M`, and `FPSCR_N`.
- Integration role: proves that `sh3e` accepts SH3 control-register instructions together with the scalar FP instruction family, including load/store and conversion paths.
- Risks and study notes: because the file has no “introduced into sh3e” body, the interesting part is the inherited architecture lattice. Pay attention to which FP ops come from `arch_sh2e_up` versus `arch_sh2a_or_sh3e_up`; that split is the visible explanation for why `fsqrt` is present alongside older SH2E FP instructions.
