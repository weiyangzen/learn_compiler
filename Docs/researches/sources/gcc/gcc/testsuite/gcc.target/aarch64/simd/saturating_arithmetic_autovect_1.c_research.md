# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/saturating_arithmetic_autovect_1.c

## Purpose
- uadd_lane: { xfail *-*-* } dup\tv([0-9]+).8b, w0 uqadd\tb([0-9]+), (?:b\1, b0|b0, b\1) umov\tw0, v\2.b\[0\] ret The file is executed as a `assemble` testsuite case.

## Important APIs/Data Structures
- Macro scaffolding drives coverage through `UT`, `VT`, `UMAX`, `UMIN`.

## Control Flow
- Control flow is largely compile-time: macros expand many near-identical wrappers so the backend sees a broad matrix of operations.

## Dependencies
- It depends on header inputs `limits.h, arm_neon.h, saturating_arithmetic_autovect.inc` for vector types, intrinsics, limits, or runtime helpers.

## Integration Points
- The file integrates with GCC's AArch64 testsuite by expressing expectations through `dg-*` directives rather than through project-internal APIs.
- Its primary compiler integration point is `arm_neon.h`, which lowers the source-level intrinsic calls into GCC builtin handling and backend patterns.
- `check-function-bodies` ties the source wrappers to exact or regex-based assembly bodies, so backend pattern selection is part of the observable contract.

## Risks
- Instruction-matching tests are sensitive to backend scheduling, register allocation, and pattern naming changes that preserve correctness but alter assembly text.
- Heavy macro expansion makes failures harder to localize because many generated functions share the same structural template.

## Test/Build Signals
- `dg-do assemble` is the primary mode signal.
- Build flags encoded in the test are `-O2 --save-temps -ftree-vectorize`.
- Post-build validation uses `check-function-bodies "**" "" "-DCHECK_ASM"`.
