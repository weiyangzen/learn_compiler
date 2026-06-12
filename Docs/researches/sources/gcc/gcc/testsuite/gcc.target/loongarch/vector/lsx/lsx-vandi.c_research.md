# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vandi.c

## Purpose
This file tests the immediate-mask form of vector AND on byte lanes. It ensures that `__lsx_vandi_b` applies a constant 8-bit mask independently to every byte element in the vector.

## Important APIs and Data Structures
- `__lsx_vandi_b`
- `__m128i` for input and expected output vectors.
- `ASSERTEQ_64` for comparison.

## Control Flow
The program is very small and linear. Each case sets `__m128i_op0`, calls `__lsx_vandi_b(op0, imm)`, and compares the output with a precomputed vector. The chosen immediates include values such as `0x36`, `0x39`, `0xbd`, and `0x66`, which demonstrate both zeroing and selective bit retention. The final case is the main nontrivial one, showing how a real byte pattern is masked by `0x66`.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- `-mlsx -w -fno-strict-aliasing`

## Integration Points
This file is part of the target-specific LSX intrinsic test corpus. It validates immediate-operand parsing in the frontend and correct code generation for bytewise vector-AND immediate operations.

## Risks
- Coverage is intentionally compact and only targets the byte-immediate variant.
- Immediate semantics are inferred through expected constants rather than explanatory comments.
- As elsewhere, vector setup uses pointer reinterprets and depends on `-fno-strict-aliasing`.

## Test/Build Signals
- Successful compile requires LSX intrinsic availability.
- Runtime equality checks are the real signal.
- A backend bug in immediate encoding or per-byte application should fail deterministically.
