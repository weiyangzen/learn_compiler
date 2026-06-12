# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect_copy_lane_1.c

## Purpose
- intrinsic-specific vector operation coverage. It is compile-only and mainly guards instruction selection or vectorizer decisions. The test also inspects final assembly for specific AArch64 mnemonics.

## Important APIs/Data Structures
- Assembler patterns/oracles: ins\\tv0.b\\\[7\\\], v1.b\\\[6\\\]; ins\\tv0.h\\\[3\\\], v1.h\\\[2\\\]; zip1\\tv0.2s, v0.2s, v1.2s; fmov\\td0, d1; ins\\tv0.b\\\[7\\\], v1.b\\\[15\\\]; ins\\tv0.b\\\[7\\\], v1.b\\\[6\\\] (expected 4x); ins\\tv0.h\\\[3\\\], v1.h\\\[2\\\] (expected 3x); zip1\\tv0.2s, v0.2s, v1.2s (expected 3x); fmov\\td0, d1 (expected 3x); ins\\tv0.b\\\[7\\\], v1.b\\\[15\\\] (expected 4x).
- The test data structures are AArch64 NEON vector types such as float32x2_t, float32x4_t, float64x1_t, float64x2_t, int16x4_t, int16x8_t, int32x2_t, int32x4_t, int64x1_t, int64x2_t.
- Local macros shape the test surface: BUILD_TEST.

## Control Flow
- The file is a straight-line code-generation probe with no meaningful runtime path; success is determined by compilation and post-compile scans.

## Dependencies
- Direct includes: arm_neon.h.
- DejaGnu harness directives constrain execution and options: dg-do compile; dg-options "-O3".
- The test depends on GCC exposing the expected AArch64 NEON builtin types and intrinsic declarations from `arm_neon.h`.

## Integration Points
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.

## Test/Build Signals
- Harness mode/options: dg-do compile; dg-options "-O3".
- Counted assembler expectations: `ins\\tv0.b\\\[7\\\], v1.b\\\[6\\\]` x4; `ins\\tv0.h\\\[3\\\], v1.h\\\[2\\\]` x3; `zip1\\tv0.2s, v0.2s, v1.2s` x3; `fmov\\td0, d1` x3; `ins\\tv0.b\\\[7\\\], v1.b\\\[15\\\]` x4; `ins\\tv0.h\\\[3\\\], v1.h\\\[7\\\]` x3.
- Assembler/body expectations: `ins\\tv0.b\\\[7\\\], v1.b\\\[6\\\]`; `ins\\tv0.h\\\[3\\\], v1.h\\\[2\\\]`; `zip1\\tv0.2s, v0.2s, v1.2s`; `fmov\\td0, d1`; `ins\\tv0.b\\\[7\\\], v1.b\\\[15\\\]`; `ins\\tv0.h\\\[3\\\], v1.h\\\[7\\\]`.
- A successful build means the file compiled and its post-compile scans matched the expected backend behavior.
