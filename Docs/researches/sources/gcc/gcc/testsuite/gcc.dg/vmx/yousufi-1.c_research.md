# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/yousufi-1.c

## Purpose
This regression test checks `vec_ctu`, converting `vector float` to `vector unsigned int`, for very small positive values. The file comment notes a historical simulator issue for values below roughly `0.0039`.

## Important APIs/data structures
- Input vector is `{0.003, 0.003, 0.003, 0.003}`.
- `vec_ctu(input, 1)` is the builtin under test.
- Expected result is the zero vector.

## Control flow
- `test()` computes `output = vec_ctu(input, 1)`.
- It checks `vec_all_eq(output, expect)`.

## Dependencies
- Uses the VMX conversion builtin and `harness.h`.

## Integration points
- Narrow regression coverage for float-to-unsigned conversion rounding/truncation near zero.

## Risks
- Only one magnitude and shift parameter are covered.
- The historical issue mentioned is environment-specific, so interpretation depends on the target/runtime combination.

## Test/build signals
- Runtime equality check labeled `"vec_ctu"`.
