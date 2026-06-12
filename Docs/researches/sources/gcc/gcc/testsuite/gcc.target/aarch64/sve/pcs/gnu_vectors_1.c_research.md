# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/gnu_vectors_1.c

## Purpose
This compile-only test bridges SVE intrinsics to GNU fixed-size vector parameters. It verifies that GCC lowers the SVE-produced values into the by-memory argument form expected for 256-bit GNU vectors instead of trying to treat them as native scalable-vector PCS arguments.

## Important APIs/data structures
local functions: mfloat8_caller, bfloat16_caller, float16_caller, float32_caller, float64_caller, int8_caller, int16_caller, int32_caller, int64_caller, uint8_caller, uint16_caller, uint32_caller, and 1 more; ACLE entry points: svdup_mf8, svdup_bf16, svdup_f16, svdup_f32, svdup_f64, svindex_s8, svindex_s16, svindex_s32, svindex_s64, svindex_u8, svindex_u16, svindex_u32, and 1 more; attributes/macros affecting ABI: vector_size (32; GNU vector typedefs: mfloat8x32_t, bfloat16x16_t, float16x16_t, float32x8_t, float64x4_t, int8x32_t, int16x16_t, int32x8_t, int64x4_t, uint8x32_t, uint16x16_t, uint32x8_t, and 1 more.

## Control flow
Each `*_caller` constructs a fixed 256-bit value from SVE intrinsics and forwards it to a prototype that uses a GNU `vector_size(32)` type. There is no executable logic in the callee side; the test instead relies on `scan-assembler-times` patterns to confirm that GCC spills the value to the outgoing stack area with the right `st1*` forms.

## Dependencies
headers: <arm_sve.h>; attributes: vector_size (32; SVE ACLE intrinsics: svdup_mf8, svdup_bf16, svdup_f16, svdup_f32, svdup_f64, svindex_s8, svindex_s16, svindex_s32, svindex_s64, svindex_u8, and 3 more; the GCC testsuite dg harness and `check-function-bodies` / `scan-assembler` support.

## Integration points
The file integrates with the AArch64 SVE PCS testsuite under `gcc.target/aarch64/sve/pcs`; it is consumed by the DejaGnu dg driver rather than by user-facing build rules; extra assembler regexes pin down specific instructions, offsets, or absences.

## Risks
These bridge tests are sensitive to GCC misclassifying fixed-size GNU vectors as scalable SVE values, or vice versa. That kind of bug usually shows up only at language-boundary or ABI-boundary integration points.

## Test/build signals
`dg-do`: compile; `dg-options`: -O -msve-vector-bits=256 -fomit-frame-pointer; `dg-final` blocks: 5; `check-function-bodies`: 0; `scan-assembler*`: 10; `dg-error`: 0.
