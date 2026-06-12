# Research: sources/gcc/gcc/config/i386/f16cintrin.h

## Purpose
This header exposes the F16C conversion intrinsics that translate between IEEE half-precision values packed in integer lanes and single-precision scalar/vector floats. It bridges the Intel intrinsic API to GCC builtins and handles the immediate-rounding operand rules.

## Important APIs/data structures
- `_cvtsh_ss`, `_cvtss_sh`
- `_mm_cvtph_ps`, `_mm256_cvtph_ps`
- `_mm_cvtps_ph`, `_mm256_cvtps_ph`
- Internal vector temporaries: `__v8hi`, `__v4sf`, `__v8sf`

## Control flow
1. Enforces inclusion through `<x86intrin.h>` or `<immintrin.h>`.
2. Temporarily enables `target("f16c")` when `__F16C__` is absent.
3. Defines load/convert wrappers for half-to-float conversions using `__builtin_ia32_vcvtph2ps*`.
4. For float-to-half conversions, uses inline functions under `__OPTIMIZE__` and macro fallbacks otherwise so the rounding control immediate remains a compile-time constant.
5. Pops the temporary target state.

## Dependencies
- Depends on vector and intrinsic base types from the umbrella x86 headers.
- Uses GCC x86 builtins `__builtin_ia32_vcvtph2ps`, `__builtin_ia32_vcvtph2ps256`, `__builtin_ia32_vcvtps2ph`, and `__builtin_ia32_vcvtps2ph256`.

## Integration points
- Frontend-visible API for half/single conversion intrinsics.
- Must match backend builtin signatures and target feature predicates.
- Commonly consumed by numeric libraries that want hardware half conversion without writing inline assembly.

## Risks
- Immediate rounding arguments are instruction-encoded; if callers pass non-constant values in the macro-sensitive paths, compilation behavior matters.
- The scalar `_cvtsh_ss` and `_cvtss_sh` helpers pack values through vectors, so any type-layout mismatch would be visible quickly.
- F16C availability is runtime/target dependent; compiling code does not guarantee safe execution on older CPUs.

## Test/build signals
- Header compiles are the primary build signal.
- Useful regression signals include tests that validate constant-immediate handling, scalar lane placement, and expected codegen for half conversion instructions.
