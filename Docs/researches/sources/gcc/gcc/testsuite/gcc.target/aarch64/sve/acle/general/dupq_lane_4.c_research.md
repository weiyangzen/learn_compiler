# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/dupq_lane_4.c

## Purpose
ACLE intrinsic coverage test that compiles calls around svuint16_t, svdupq_lane_u16, svindex_u16 and checks that GCC lowers them to the intended SVE semantics.

## Important APIs/Data Structures
- ACLE intrinsics: svuint16_t, svdupq_lane_u16, svindex_u16.
- Macros/template machinery: TYPE, DUPQ, INDEX, COUNT.
- Local source/header dependencies from the allowed set: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/dupq_lane_1.c.

## Control Flow
- Control flow is minimal and mostly linear, because the file exists to isolate a single intrinsic expansion, diagnostic, or optimization case.

## Dependencies
- Includes: dupq_lane_1.c.
- DejaGnu contract: dg-options "-O2".
- Runtime execution depends on the `aarch64_sve_hw` target selector providing real SVE hardware in the testsuite.

## Integration Points
- The file integrates with the AArch64 SVE testsuite as an isolated regression target rather than with broader project runtime code.

## Risks
- Hardware-only execution means failures can be target-environment specific and may not reproduce on non-SVE hosts.

## Test/Build Signals
- Primary mode: `run { target aarch64_sve_hw`.
- Build flags: `-O2`.
- Passing requires execution on an SVE-capable AArch64 target selected by the testsuite.
