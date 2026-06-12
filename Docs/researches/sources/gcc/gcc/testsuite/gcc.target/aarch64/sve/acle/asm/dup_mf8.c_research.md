# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/dup_mf8.c

## Purpose
Exercises duplication of `mfloat8_t` scalars into SVE `svmfloat8_t` vectors in `dup_mf8.c`. It focuses on register-sourced scalar duplication and the distinctions between unpredicated, merge-predicated, and don’t-care forms for a newer low-precision type.

## Important APIs/data structures
Uses `svdup_n_mf8`, `svdup_mf8`, and `_m`/`_x` variants through `TEST_UNIFORM_ZX`. The important data structures are `mfloat8_t` scalar inputs and `svmfloat8_t` vector outputs.

## Control flow
The file has exactly three cases: plain duplication from `w0`, merge-predicated duplication that must preserve inactive lanes via `movprfx`, and the `_x` form that can lower to the same simple move as the plain case. Each function is one intrinsic call plus return.

## Dependencies
All files include `test_sve_acle.h`, which defines `INVOKE` and the `TEST_*` macro wrappers used to build callable test functions in both `TEST_FULL` and overload modes. The leading `dg-final` directive invokes `check-function-bodies` with `-DCHECK_ASM`, so the block comments become assembly regex expectations checked by the GCC testsuite harness. This file depends on the compiler and headers understanding the `mfloat8_t` type family and its SVE vector counterpart.

## Integration points
It extends the general duplication coverage to the mfloat8 ACLE surface, which often lands later than integer and FP support and therefore benefits from explicit backend checks.

## Risks
Low-precision types frequently expose backend feature-gating or register-class bugs. Predicated and unpredicated forms can silently collapse onto the wrong instruction sequence if the type is treated like ordinary bytes.

## Test/build signals
Success is a passing asm-body regex match for the three generated functions under the GCC AArch64 SVE testsuite.
