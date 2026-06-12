# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vand.c

## Purpose
This file is a focused runtime test for the plain LSX vector bitwise-AND instruction wrapper. It verifies that `__lsx_vand_v` preserves standard lane-independent bitmask behavior across a set of representative 128-bit patterns.

## Important APIs and Data Structures
- `__lsx_vand_v`
- `__m128i` vectors used as raw bit containers.
- `ASSERTEQ_64` for 128-bit result validation.

## Control Flow
`main` is a sequence of independent cases. Each one initializes two vectors, computes `__lsx_vand_v(op0, op1)`, and compares the result against a literal expected vector. The data set includes all-zero, all-one, partially masked, identical-operand, and mixed sparse-bit patterns. There is no branching logic besides assertion handling.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- DejaGNU compile options: `-mlsx -w -fno-strict-aliasing`

## Integration Points
The file integrates with GCC's LoongArch LSX execution tests. It checks that the intrinsic declaration resolves correctly and that backend lowering preserves raw bitwise semantics for full 128-bit vectors.

## Risks
- This is a narrow semantic test: it checks value correctness but not instruction scheduling, register allocation corner cases, or assembler spelling.
- The test data is hand-encoded as 64-bit stores, so readability depends on recognizing hex masks.
- The many unused locals are boilerplate and can distract from the single intrinsic under test.

## Test/Build Signals
- Must compile with LSX support.
- Runtime pass is silent completion.
- Any incorrect lowering or execution should surface as an `ASSERTEQ_64` mismatch tied to the corresponding source line.
