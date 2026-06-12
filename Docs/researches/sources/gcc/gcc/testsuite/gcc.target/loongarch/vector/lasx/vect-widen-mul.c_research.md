# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/vect-widen-mul.c

## Purpose
This test verifies widening multiply recognition from 16-bit inputs to 32-bit outputs for both signed and unsigned element types.

## Important APIs/Data Structures
- `wide_umul(uint32_t *foo, uint16_t *a, uint16_t *b)`.
- `wide_smul(int32_t *foo, int16_t *a, int16_t *b)`.
- Expected instructions are `xvmulwev.w.h`, `xvmulwod.w.h`, `xvmulwev.w.hu`, and `xvmulwod.w.hu`.

## Control Flow
- Both functions are simple `for` loops with one multiply assignment per iteration.
- The optimizer should turn them into vector widening multiplies over even and odd lanes.

## Dependencies
- `<stdint.h>`.
- `-O3 -mlasx`.

## Integration Points
- Companion to the widening add/sub tests.
- Useful for verifying vectorizer recognition of narrow-input wide-output arithmetic kernels.

## Risks
- The test is assembly-presence based, so alternate correct lowerings could fail it.
- Runtime value correctness is inferred, not executed.

## Test/Build Signals
- Positive scans for the four widening multiply mnemonics.
- Compile-only.
