# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/fft.c

## Purpose
- Encodes the first stage of a 64-point inverse FFT using VMX `vector float` operations, primarily as a dense compile-time backend stressor.
- The file combines arithmetic, transposition, and strided memory access patterns representative of real signal-processing kernels.

## Important APIs and Data Structures
- `transpose4x4` uses `vec_mergeh` and `vec_mergel` to transpose a 4x4 block of vector rows.
- `vec_ifft64` performs repeated `vec_add` and `vec_sub` operations over `real` and `imag` work arrays, then stores transposed results into the output buffer.

## Control Flow
- The outer loop walks four groups, loading real and imaginary quarters from strided positions in `x0`.
- For each group it computes butterfly-style sums and differences, transposes four-lane blocks, and writes both real and imaginary outputs into specific regions of `x1`.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.

## Integration Points
- This source integrates with vector float arithmetic, temporary array handling, and register allocation under high pressure.
- It sits in the same family as `dct.c` and `newton-1.c`: numerically motivated code used mainly to exercise lowering of nontrivial VMX kernels.

## Risks
- No execution-time oracle validates the FFT stage numerically.
- The comments document the intended mathematics, but compile-only coverage means semantic mistakes need separate tests to be detected.

## Test and Build Signals
- This source is structured as a compile-side regression: there is no in-file runtime oracle, so acceptance or expected diagnostics are the main signal.
- The explicit `dg-do compile` directive identifies the file as a code-generation stress test.
- GCC testsuite directives mark this translation unit as a compile-only regression.
