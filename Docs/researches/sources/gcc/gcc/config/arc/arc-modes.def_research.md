# Research: sources/gcc/gcc/config/arc/arc-modes.def

## Purpose
This file declares ARC-specific machine modes. It adds extra condition-code modes and vector integer modes beyond GCC’s generic defaults so the ARC backend can model its comparison semantics and SIMD register shapes.

## Important APIs/Data Structures
- `CC_MODE(...)` entries define ARC condition-code modes such as `CC_ZN`, `CC_Z`, `CC_V`, `CC_C`, `CC_FP_GT`, `CC_FPU`, and related floating-point variants.
- `VECTOR_MODES(INT, 4)`, `VECTOR_MODES(INT, 8)`, and `VECTOR_MODES(INT, 16)` request integer vector mode families like `V4QI`, `V8HI`, `V4SI`, and `V2DI`.

## Control Flow
- The file is consumed by GCC’s mode-generation machinery, not executed directly.
- During build-time code generation, the entries become enum values, predicates, and helper tables used by the ARC backend and generic RTL infrastructure.
- During compilation, ARC comparison selection and SIMD operations rely on these generated modes being available.

## Dependencies
- Depends on GCC’s `machmode.def` inclusion framework and on ARC backend code that references the generated mode names.
- The SIMD vector declarations relate directly to user-visible ARC SIMD builtins and patterns.

## Integration Points
- `arc_select_cc_mode` and machine-description patterns declared elsewhere depend on these custom CC modes.
- `arc-simd.h` intrinsics and ARC vector instruction patterns assume the listed vector modes exist.

## Risks
- Mode changes can break generated files, machine-description patterns, or builtin lowering in ways that appear far from this source file.
- Condition-code mode semantics must align with actual instruction flag behavior; otherwise compare/branch optimizations can go wrong.

## Test/Build Signals
- Successful GCC mode-generation and ARC backend compilation are the first signals that the declarations remain structurally valid.
- Target tests should exercise integer vector operations and multiple comparison forms to confirm the mode inventory matches backend usage.
