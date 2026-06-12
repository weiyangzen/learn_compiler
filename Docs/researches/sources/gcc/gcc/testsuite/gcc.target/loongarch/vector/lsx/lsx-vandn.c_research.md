# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vandn.c

## Purpose
This file validates LSX vector AND-NOT behavior through `__lsx_vandn_v`. It checks that the intrinsic implements bitwise `(~op0) & op1` semantics on full 128-bit vectors.

## Important APIs and Data Structures
- `__lsx_vandn_v`
- `__m128i` for operands and expected results.
- `ASSERTEQ_64` from the shared correctness helper header.

## Control Flow
`main` consists of a series of independent assertions. For each case, the file writes operand patterns into two vectors, computes the AND-NOT intrinsic, and compares against a literal expected vector. The cases demonstrate characteristic identities: zero `op0` passes `op1` through, equal operands cancel to zero, zero `op1` forces zero output, and mixed masks show selective clearing.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- DejaGNU options: `-mlsx -w -fno-strict-aliasing`

## Integration Points
This is a LoongArch LSX runtime regression under the GCC testsuite. It validates that intrinsic lowering preserves the polarity of the NOT operand, which is an easy place for backend or mnemonic mapping mistakes.

## Risks
- The file only tests the vector form, not any immediate variant.
- Because the semantics are purely bitwise, some cases look trivial; if future bugs are lane-width-specific, this file may not isolate them.
- Boilerplate locals and raw hex stores reduce readability.

## Test/Build Signals
- LSX-enabled compilation is mandatory.
- Passing behavior is a clean run with no assertion failures.
- A swapped operand order or missing NOT would show up immediately in the expected masks.
