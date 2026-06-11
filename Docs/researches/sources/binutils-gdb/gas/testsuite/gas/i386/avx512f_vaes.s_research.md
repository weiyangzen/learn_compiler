# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512f_vaes.s

Source group: `group-000235-f54f2d5d0a08`
Grouped report: `Docs/researches/groups/group-000235-f54f2d5d0a08_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f_vaes.s`
Purpose: GAS i386 tests for 32-bit AVX-512F + VAES instruction assembly. It validates `vaesdec`, `vaesdeclast`, `vaesenc`, and `vaesenclast`.

Important symbols/configuration:
- `_start` again serves as a container label only.
- `.intel_syntax noprefix` repeats the same opcode families in Intel syntax after AT&T coverage.
- Each instruction is tested in register-register-register form plus memory-source forms with complex and boundary displacement cases, including `8128(%edx)` / `[edx+8128]` labeled `Disp8`.

Dependencies: Depends on GAS support for AVX-512 VAES opcode selection, `zmm` operands in 32-bit mode, EVEX memory encoding, and syntax-mode operand reordering.

Integration role: Provides focused assembler regression coverage for VAES instructions without masking/broadcast noise, ensuring baseline EVEX VAES handling works in both parser dialects.

Risks:
- No mask/zeroing variants are exercised here, so this file does not cover the full EVEX surface.
- No negative tests or 128/256-bit VL forms are present.
- Correctness of expected machine encoding is external to this snippet.

Study notes:
- This file is intentionally narrower than the GFNI one: it isolates plain three-operand VAES forms.
- The displacement boundary cases suggest attention to compressed-disp behavior for `zmm` memory operands in 32-bit addressing mode.
