# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512f_gfni.s

Source group: `group-000235-f54f2d5d0a08`
Grouped report: `Docs/researches/groups/group-000235-f54f2d5d0a08_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f_gfni.s`
Purpose: GAS i386 testsuite input for 32-bit parsing/encoding of AVX-512F + GFNI instructions. It exercises both AT&T and Intel syntax for `vgf2p8affineqb`, `vgf2p8affineinvqb`, and `vgf2p8mulb`.

Important symbols/configuration:
- `_start` is just a test anchor; there is no runtime behavior under test.
- `.intel_syntax noprefix` switches parser mode mid-file so the same instruction families are validated in both syntaxes.
- Masking and zeroing forms are covered with `{%k7}` / `{%k7}{z}` and `k7` / `k7{z}`.
- Immediate operands are tested with both hex (`0xab`) and decimal (`123`).
- Memory operands cover complex 32-bit addressing, large negative displacement, and EVEX compressed-disp/broadcast forms such as `1016(%edx){1to8}` and `[edx+1016]{1to8}`.

Dependencies: Relies on GAS i386 backend support for EVEX encodings, AVX-512 register classes (`zmm`, `k`), GFNI opcode tables, Intel-vs-AT&T operand order handling, and broadcast/compressed-displacement rules.

Integration role: This is a regression/acceptance test input for assembler front-end and encoder logic, especially feature combinations where GFNI is exposed only through AVX-512 forms in 32-bit mode.

Risks:
- The file is coverage-oriented, not self-checking in isolation; expected bytes/errors live elsewhere in the testsuite.
- Duplicate-looking lines are intentional parser coverage, but they make omissions hard to notice manually.
- Only positive cases are visible here; no invalid-form coverage is shown.

Study notes:
- Compare operand ordering across syntax modes: AT&T places immediates first and destination last; Intel puts destination first and immediate last.
- The `Disp8` comments mark boundary-sensitive cases likely intended to verify EVEX compressed displacement scaling.
- Broadcast appears only on affine instructions, matching their memory-source form expectations in this file.
