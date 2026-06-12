# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/gnu_vectors_3.c

## Purpose
This compile-only test uses a tiny 4-byte GNU vector to show where the normal AAPCS register rules stop and an extra stack argument begins. It also verifies that GCC can still materialize the stacked value through SVE loads/stores when `-msve-vector-bits=256` is active.

## Important APIs/data structures
local functions: passthru_x0, passthru_x1, load, store, __attribute__, stack_caller; attributes/macros affecting ABI: vector_size (4, noipa; GNU vector typedefs: int8x4_t.

## Control flow
The early helpers `passthru_x0`, `passthru_x1`, `load`, and `store` establish the ordinary scalar-vector ABI baseline for a 4-byte GNU vector. The interesting path is `stack_caller`, which passes a ninth vector argument by stack to `stack_callee`; the callee stores that value through an SVE predicate and the regexes lock down both the caller store and callee reload.

## Dependencies
attributes: vector_size (4, noipa; the GCC testsuite dg harness and `check-function-bodies` / `scan-assembler` support.

## Integration points
The file integrates with the AArch64 SVE PCS testsuite under `gcc.target/aarch64/sve/pcs`; it is consumed by the DejaGnu dg driver rather than by user-facing build rules; extra assembler regexes pin down specific instructions, offsets, or absences.

## Risks
These bridge tests are sensitive to GCC misclassifying fixed-size GNU vectors as scalable SVE values, or vice versa. That kind of bug usually shows up only at language-boundary or ABI-boundary integration points.

## Test/build signals
`dg-do`: compile; `dg-options`: -O -msve-vector-bits=256; `dg-final` blocks: 6; `check-function-bodies`: 0; `scan-assembler*`: 6; `dg-error`: 0.
