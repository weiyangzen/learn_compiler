# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvori.c

## Purpose
This file tests the immediate-form byte-wise vector OR intrinsic. It validates that GCC broadcasts the immediate byte correctly and applies OR against each byte lane of the input vector.

## Important APIs/Data Structures
- `__lasx_xvori_b`: immediate byte OR intrinsic.
- `__m256i`: container for source and expected byte-packed vectors.
- `ASSERTEQ_64`: shared verification macro.
- A range of immediate bytes, including `0x01`, `0x6c`, `0x9f`, `0xbf`, and `0xe0`, to exercise both sparse and dense masks.

## Control Flow
The test is a sequence of immediate OR examples. Each example seeds one source vector, computes an expected vector assuming the immediate is replicated into every byte, invokes `__lasx_xvori_b`, and checks the full result. Several cases use zero inputs to turn the output into a direct visible encoding of the immediate broadcast.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- `-mlasx -w -fno-strict-aliasing`

## Integration Points
- Validates the immediate logical-op builtin path for LASX.
- Complements `xvor` by checking the form where one operand is encoded as an immediate rather than read from a vector register.
- Uses the same testsuite conventions as the rest of the LoongArch LASX directory, so failures surface uniformly.

## Risks
- The file demonstrates semantic correctness but not exact instruction encoding in generated assembly.
- Immediate-oriented tests can miss bugs that only appear when both operands are dynamic registers.
- The compact file size means less operand diversity than some larger arithmetic tests.

## Test/Build Signals
- Requires LASX-enabled compilation.
- Returns `0` on success with no output.
- Uses `ASSERTEQ_64` to report precise mismatches and abort on failure.
