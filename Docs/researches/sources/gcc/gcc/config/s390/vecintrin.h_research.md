# Research: sources/gcc/gcc/config/s390/vecintrin.h

## Purpose
This header exposes the S/390 vector intrinsic API by mapping user-friendly names onto GCC S/390 builtins. It covers arithmetic, compares, mask generation, floating-point classification, conversion, and utility helpers such as cache-line-boundary queries.

## Important APIs/Data Structures
- Floating-point class masks: `__VEC_CLASS_FP_*`, plus grouped masks such as `__VEC_CLASS_FP_NAN` and `__VEC_CLASS_FP_NOT_NORMAL`.
- `vec_step(x)` wraps `__builtin_s390_vec_step` with a type-sensitive expression form.
- `__lcbb(const void *ptr, int bndry)` translates byte boundary sizes into the encoded operand expected by `__builtin_s390_lcbb`.
- Hundreds of macro aliases map public names like `vec_addc`, `vec_cmpge`, `vec_extract`, `vec_gfmsum`, and `vec_convert_to_fp16` to `__builtin_s390_*` entry points.
- Statement-expression helpers such as `vec_all_nan`, `vec_all_numeric`, `vec_any_nan`, and `vec_any_numeric` wrap builtin condition-code queries.

## Control Flow
- Most of the file is direct macro aliasing from public intrinsic names to GCC builtins.
- `__lcbb` uses a `switch` to encode supported boundaries from 64 through 4096 and returns `0` for unsupported values.
- The floating-point predicate helpers call `__builtin_s390_vec_fp_test_data_class`, inspect the generated condition code, and collapse that to a boolean-like integer result.

## Dependencies
- Depends entirely on the S/390 vector builtin set being recognized by the frontend and backed by the target port.
- Requires GNU statement-expression and `__typeof__` extensions for helpers like `vec_step` and the predicate macros.
- Typically reaches user code via `s390intrin.h` when `__VEC__` is defined.

## Integration Points
- Serves as the public façade for the backend builtin registrations in the S/390 vector port.
- Exposes names intended to match platform intrinsic conventions so user code can write portable-ish vector operations while still targeting GCC S/390 builtins.
- The `__lcbb` helper and classification macros bridge minor ABI/API mismatches between ergonomic source usage and builtin operand encoding.

## Risks
- `vec_any_nan` and `vec_any_numeric` declare `int __cc` but pass and test `cc`, which appears to be a real macro bug that would fail to compile or bind the wrong identifier.
- Because the header is almost entirely macro aliases, type checking and diagnostics are delegated to builtin handling; misuse often surfaces as cryptic frontend errors.
- Availability is tightly coupled to target feature gating, so exposing the header without matching vector support leads to brittle build behavior.

## Test/Build Signals
- Compile-only tests should exercise representative aliases across integer, floating-point, and mask-generation families.
- Feature tests need vector-enabled S/390 configurations and should specifically cover `vec_step`, `__lcbb`, and the FP classification helpers.
- Regression tests should catch the `cc` versus `__cc` issue in the `vec_any_*` macros.
