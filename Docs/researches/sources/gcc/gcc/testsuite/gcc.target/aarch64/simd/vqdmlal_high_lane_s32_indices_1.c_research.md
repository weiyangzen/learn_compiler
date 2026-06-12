# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vqdmlal_high_lane_s32_indices_1.c

## Purpose
- Negative test for lane-index validation on AArch64 Advanced SIMD intrinsics. The file is executed as a `assemble` testsuite case.

## Important APIs/Data Structures
- Top-level test entry points are `int main(int argc, char **argv)`.
- Key intrinsics/builtins under test include `vcreate_u64`, `vcombine_u64`, `vreinterpret_s32_u64`, `vreinterpretq_s32_u64`, `vreinterpretq_s64_u64`, `vqdmlal_high_lane_s32`.

## Control Flow
- Negative coverage is encoded by intentionally invalid intrinsic calls whose diagnostics are matched with inline `dg-error` directives.

## Dependencies
- It depends on header inputs `arm_neon.h` for vector types, intrinsics, limits, or runtime helpers.

## Integration Points
- The file integrates with GCC's AArch64 testsuite by expressing expectations through `dg-*` directives rather than through project-internal APIs.
- Its primary compiler integration point is `arm_neon.h`, which lowers the source-level intrinsic calls into GCC builtin handling and backend patterns.
- For negative tests, the integration point is the front-end diagnostic path: the test only passes if constant-range validation rejects the bad intrinsic arguments.

## Risks
- Diagnostic wording and range formatting are brittle: front-end message refactors can fail the test even when semantic validation is still correct.
- Lane-oriented tests depend on compile-time constant propagation; unexpected folding changes can move failures between parser, semantic, and backend stages.

## Test/Build Signals
- `dg-do assemble` is the primary mode signal.
- Build flags encoded in the test are `-std=c99`.
- The file embeds 2 expected compile-time diagnostic check(s).
