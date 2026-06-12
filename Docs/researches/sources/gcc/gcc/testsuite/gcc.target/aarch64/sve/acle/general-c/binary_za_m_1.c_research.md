# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/binary_za_m_1.c

## Purpose
This file is a compile-only negative interface test for GCC’s handling of `svmopa_za32_m`, `svmopa_za64_m`, `svmopa_za16_mf8_m_fpm`, and `svmopa_za32_mf8_m_fpm`. Rather than validating runtime results, it verifies that the ACLE declarations, overload resolution rules, argument count checks, immediate-range checks, and target-state requirements produce the intended diagnostics.

## Important APIs/Data Structures
Important APIs are `svmopa_za32_m`, `svmopa_za64_m`, `svmopa_za16_mf8_m_fpm`, and `svmopa_za32_mf8_m_fpm`. Data structures and parameter types explicitly exercised include `svbool_t`, `svint8_t`, `svuint8_t`, `svint16_t`, `svint32_t`, `svfloat16_t`, `svfloat32_t`, and `svfloat64_t`. Function-level state annotations visible here are `__arm_streaming` and `__arm_inout("za")`. The source usually drives the API surface by calling the same intrinsic in both valid and invalid forms so GCC must choose the right overloaded builtin or emit a targeted error.

## Control Flow
Control flow is linear and diagnostic-driven. The file defines 5 top-level function(s) (`f1`, `f2`, `f3`, `f4`, and `f5`) and sequences a set of intrinsic invocations annotated with `dg-error` expectations. There is effectively no algorithmic branching; each statement is an independent compile-time probe, and this file contains 23 expected diagnostic marker(s).

## Dependencies
Visible dependencies are `arm_sme.h` and directives `dg-do compile`, target pragmas `"arch=armv9-a+sme"`, `"arch=armv9-a+sme-i16i64"`, and `"arch=armv9-a+sme-f8f16+sme-f8f32"`. The file depends on GCC’s ACLE headers exposing the right overload set for the enabled ISA extensions and language mode.

## Integration Points
The integration point is GCC front-end validation: C parsing, overload matching in the ACLE headers, constant-expression checking for immediates, target-feature availability, and SME state rules such as streaming mode or `za` ownership. DejaGnu then matches the emitted diagnostics against the inline expectations, making wording and argument numbering part of the test contract.

## Risks
These tests are highly effective at catching user-visible API regressions, but they are also vulnerable to churn in diagnostic wording, argument-index descriptions, or overload naming. They do not prove code generation quality, and broad header refactors can invalidate large numbers of expectations even if the underlying semantic rules are unchanged.

## Test/Build Signals
## Test/build signals
compile-only execution, 23 expected `dg-error` annotation(s), directives `dg-do compile`, pragmas `"arch=armv9-a+sme"`, `"arch=armv9-a+sme-i16i64"`, and `"arch=armv9-a+sme-f8f16+sme-f8f32"`. Success means the compiler rejects the intended bad forms and accepts the unannotated good forms in the same translation unit.
