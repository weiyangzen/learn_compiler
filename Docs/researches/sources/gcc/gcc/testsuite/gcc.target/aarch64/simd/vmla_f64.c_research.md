# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vmla_f64.c

## Purpose
- Test the vmla_f64 AArch64 SIMD intrinsic. The file is executed as a `run` testsuite case.

## Important APIs/Data Structures
- Top-level test entry points are `int main(void)`.
- Key intrinsics/builtins under test include `abort`, `vcreate_f64`, `vget_lane_f64`, `vmla_f64`, `__builtin_fabs`.
- Macro scaffolding drives coverage through `EPS`.

## Control Flow
- The file uses 1 explicit conditional guard(s) to detect overflow cases, compare results, or trigger failure paths.
- Runtime tests execute from `main`, build expected vectors/scalars, compare actual results, and call `abort()` on mismatch.

## Dependencies
- It depends on header inputs `arm_neon.h` for vector types, intrinsics, limits, or runtime helpers.
- Runtime validation also depends on the C library `abort()` symbol being available in the test harness.

## Integration Points
- The file integrates with GCC's AArch64 testsuite by expressing expectations through `dg-*` directives rather than through project-internal APIs.
- Its primary compiler integration point is `arm_neon.h`, which lowers the source-level intrinsic calls into GCC builtin handling and backend patterns.
- `dg-do run` cases additionally integrate with the execution harness, so both code generation and runtime semantics must remain stable.

## Risks
- Runtime comparisons can mask edge cases not explicitly instantiated; this is especially relevant for NaN behavior, rounding modes, and signed overflow boundaries.
- Heavy macro expansion makes failures harder to localize because many generated functions share the same structural template.
- Lane-oriented tests depend on compile-time constant propagation; unexpected folding changes can move failures between parser, semantic, and backend stages.

## Test/Build Signals
- `dg-do run` is the primary mode signal.
- Build flags encoded in the test are `-O3`.
- Runtime correctness is signaled by reaching process exit without calling `abort()`.
