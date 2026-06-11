# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512f_gfni.s

Source group: `group-000246-df59e13251a6`
Grouped report: `Docs/researches/groups/group-000246-df59e13251a6_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512f_gfni.s`
Purpose: assembler acceptance/encoding coverage for 64-bit AVX-512 GFNI instructions that require `AVX512F` plus `GFNI`. It exercises AT&T syntax first, then Intel syntax after `.intel_syntax noprefix`.

Important symbols/configuration:
- `_start` is only a test entry label; there is no runtime logic.
- Covered mnemonics: `vgf2p8affineqb`, `vgf2p8affineinvqb`, `vgf2p8mulb`.
- Variants include plain register form, masked form `%{k7}`, zero-masking `%{k7}{z}`, memory operands, immediate operands for the affine instructions, and broadcast `{1to8}` where allowed.
- Comments like `Disp8` mark displacement-boundary cases intended to hit EVEX compressed displacement encoding.

Dependencies:
- Depends on GAS x86-64 parser/encoder understanding EVEX opmask syntax, ZMM registers, immediate operands, and Intel/AT&T syntax switching.
- Semantically tied to AVX-512/GFNI instruction tables in the assembler backend, but this file itself is pure test input.

Integration role:
- Serves as a positive testsuite source to verify that GAS accepts and encodes GFNI EVEX forms consistently across both syntaxes and across register/memory/mask/broadcast combinations.

Risks:
- Coverage is broad but selective: only ZMM-width forms are present here, so VL-width behavior is not exercised in this file.
- Boundary comments rely on exact compressed-displacement rules; if backend scaling rules change, these cases are easy to misread.
- Broadcast coverage is narrow and asymmetric across mnemonics.

Study notes:
- Compare the immediate-bearing affine forms against `vgf2p8mulb`, which has no immediate.
- Note the Intel operand order reversal relative to AT&T.
- The `[rdx+1016]{1to8}` vs `[rdx+1024]{1to8}` style boundary choices are the key encoding-stress points.
