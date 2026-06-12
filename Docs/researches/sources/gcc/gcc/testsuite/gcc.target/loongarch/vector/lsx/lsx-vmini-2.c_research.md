# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vmini-2.c

## Purpose
This file validates unsigned minimum-with-immediate LSX intrinsics. It covers byte, halfword, and doubleword forms in this source set, with literal constants used as the comparison operand for each lane. The file has 28 checks across 215 lines.

## Important APIs/Data Structures
- `__m128i`
- `__lsx_vmini_bu`
- `__lsx_vmini_hu`
- `__lsx_vmini_du`
- `ASSERTEQ_64`

Notably, this file does not include a `__lsx_vmini_wu` family, so its unsigned immediate coverage is narrower than the signed immediate file.

## Control Flow
`main` is linear and grouped by intrinsic family. It starts with byte unsigned immediate minima, then halfword unsigned immediate minima, then doubleword unsigned immediate minima. Each case prepares an input vector, computes a result with one immediate intrinsic, and compares against a manually prepared expected vector.

The expected results frequently collapse large unsigned lanes down to the literal constant, which is exactly the behavior this file is trying to lock down.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- `-mlsx -w -fno-strict-aliasing`

## Integration Points
This file checks unsigned immediate-form min lowering in the LoongArch LSX backend and complements `lsx-vmini-1.c` by covering the unsigned API surface. It also provides coverage for immediate-form doubleword unsigned minima, which are a distinct intrinsic spelling from the signed form.

## Risks
- Missing `wu` coverage means this file alone cannot speak for the full unsigned immediate min family.
- As with other immediate tests, the valid immediate domain is implicit rather than documented.
- Reviewers must infer semantics from intrinsic names and expected-value patterns.

## Test/Build Signals
- Compile signal for the exposed unsigned immediate min intrinsics used here.
- Runtime signal for byte, halfword, and doubleword per-lane unsigned minima against literals.
- Gap signal: absence of `vmini_wu` is worth noting if this file is used to judge total family coverage.
