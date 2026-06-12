# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vpickod.c

## Purpose
This file exercises odd-element selection for the `__lsx_vpickod_*` intrinsic family. It exists to verify that LSX odd-lane pick behavior, operand ordering, and element-width handling stay correct in GCC's LoongArch backend.

## Important APIs/data structures
- `__m128i` for vector operands and expected results.
- `__lsx_vpickod_b`, `__lsx_vpickod_h`, `__lsx_vpickod_w`, `__lsx_vpickod_d` as the primary APIs.
- One incidental `__lsx_vpickve2gr_bu` scalar extraction call appears mid-file without an associated assertion.
- `ASSERTEQ_64` compares the produced and expected 128-bit vectors.

## Control flow
The program is linear and repetitive: initialize operands, call one odd-pick intrinsic, assert, then continue to the next case. The operand set intentionally mixes all-zero data, all-ones data, repeated patterns, partial lane population, and asymmetric operands to expose incorrect odd-lane selection or source ordering.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- `-mlsx -w -fno-strict-aliasing` via DejaGNU comment

## Integration points
This test integrates as part of the LSX target-specific runtime suite. It complements the even-pick coverage in `lsx-vpickev.c` and depends on the same vector literal construction style and shared comparison macros.

## Risks
- The unverified `__lsx_vpickve2gr_bu` call suggests leftover scaffolding or side-coverage intent, but it adds no explicit correctness signal.
- Expected values are manual and compact, so parity or endian misunderstandings could be encoded into the oracle.
- No helper abstraction exists to document the intended lane mapping, which raises maintenance cost.

## Test/build signals
- Positive signal: repeated runtime checks across all odd-pick widths.
- Build signal: requires successful LSX intrinsic compilation.
- Gap: no assembler-level verification and no negative coverage for unsupported environments.
