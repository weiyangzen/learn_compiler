# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/gnu_vectors_2.c

## Purpose
This compile-only test covers the opposite bridge: GNU fixed-size vector inputs are forwarded to functions that expect SVE types. It checks the reload path and confirms GCC emits SVE loads rather than stale by-memory stores.

## Important APIs/data structures
local functions: mfloat8_caller, bfloat16_caller, float16_caller, float32_caller, float64_caller, int8_caller, int16_caller, int32_caller, int64_caller, uint8_caller, uint16_caller, uint32_caller, and 1 more; attributes/macros affecting ABI: vector_size (32; GNU vector typedefs: mfloat8x32_t, bfloat16x16_t, float16x16_t, float32x8_t, float64x4_t, int8x32_t, int16x16_t, int32x8_t, int64x4_t, uint8x32_t, uint16x16_t, uint32x8_t, and 1 more.

## Control flow
Each `*_caller` receives a GNU fixed-size vector argument and forwards it to an SVE-typed callee. The whole test is in the caller lowering path: assembly checks confirm that GCC reloads the outgoing value with `ld1*` into `z0` and does not re-spill it with `st1*`.

## Dependencies
headers: <arm_sve.h>; attributes: vector_size (32; the GCC testsuite dg harness and `check-function-bodies` / `scan-assembler` support.

## Integration points
The file integrates with the AArch64 SVE PCS testsuite under `gcc.target/aarch64/sve/pcs`; it is consumed by the DejaGnu dg driver rather than by user-facing build rules; extra assembler regexes pin down specific instructions, offsets, or absences.

## Risks
These bridge tests are sensitive to GCC misclassifying fixed-size GNU vectors as scalable SVE values, or vice versa. That kind of bug usually shows up only at language-boundary or ABI-boundary integration points.

## Test/build signals
`dg-do`: compile; `dg-options`: -O -msve-vector-bits=256 -fomit-frame-pointer; `dg-final` blocks: 5; `check-function-bodies`: 0; `scan-assembler*`: 10; `dg-error`: 0.
