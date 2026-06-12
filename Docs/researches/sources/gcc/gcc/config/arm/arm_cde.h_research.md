# Research: sources/gcc/gcc/config/arm/arm_cde.h

## Purpose
`arm_cde.h` provides Arm Custom Datapath Extension intrinsics as preprocessor macros layered over GCC builtins. It covers scalar coprocessor-style CDE operations, FPU/MVE-register forms, and MVE vector/predicated variants.

## Important APIs/Data Structures
- Scalar integer forms under `__ARM_FEATURE_CDE`: `__arm_cx1`, `__arm_cx1a`, `__arm_cx2`, `__arm_cx2a`, `__arm_cx3`, `__arm_cx3a` and `d` 64-bit variants.
- FPU/MVE-register forms under `__ARM_FP || __ARM_FEATURE_MVE`: `__arm_vcx1_u32`, `__arm_vcx2d_u64`, `__arm_vcx3da_u64`, and related accumulate forms.
- MVE vector forms under `__ARM_FEATURE_MVE`: `__arm_vcx1q_u8`, `__arm_vcx2q`, `__arm_vcx3qa`, plus masked `_m` variants.
- Includes `arm_mve_types.h` when MVE vector forms are enabled so vector typedef names are available.

## Control Flow
- The header first checks `__ARM_FEATURE_CDE` before exposing scalar CDE macros.
- A nested `__ARM_FP || __ARM_FEATURE_MVE` block enables register-based scalar/vector-register forms that operate on 32-bit or 64-bit quantities.
- A separate `__ARM_FEATURE_MVE` block includes MVE types and declares vector and predicated vector macros.
- Every public entry is a simple macro alias to a specific `__builtin_arm_*` name, sometimes with an explicit cast to `uint8x16_t`.

## Dependencies
- Includes `<stdint.h>`.
- Depends on predefined feature macros `__ARM_FEATURE_CDE`, `__ARM_FP`, and `__ARM_FEATURE_MVE`.
- Depends on `arm_mve_types.h` and on a family of GCC CDE builtins such as `__builtin_arm_cx*`, `__builtin_arm_vcx*`, and predicated `q` forms.

## Integration Points
- User ACLE code includes this header for CDE access.
- `arm_cde_builtins.def` appears to be the declarative builtin list that must stay synchronized with these macro names.
- MVE vector forms integrate with `arm_mve_types.h` typedefs and backend overload/predicate handling.
- Immediate-width constraints are not checked here; they are pushed into backend builtin semantics and constants from `arm.h`.

## Risks
- The header is macro-only, so type errors or unsupported feature use can produce opaque diagnostics.
- The same logical operation has scalar, register, vector, and predicated spellings; name drift with builtin definitions would be easy to miss.
- MVE vector forms reuse `v16qi`-shaped builtins with casts, so type-system safety is limited.

## Test/Build Signals
- Preprocessor gating tests should verify which forms appear under CDE-only, CDE+FP, and CDE+MVE targets.
- Compilation tests should validate scalar, 64-bit, vector, and predicated macro expansions against expected builtin names and types.
- Integration tests should confirm `arm_mve_types.h` inclusion is sufficient for vector typedef resolution.
