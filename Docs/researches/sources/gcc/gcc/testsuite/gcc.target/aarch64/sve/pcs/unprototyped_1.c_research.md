# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/unprototyped_1.c

## Purpose
This negative compile test ensures GCC rejects passing an SVE type through an unprototyped function declaration. Its purpose is to enforce the ABI rule that SVE arguments require a full prototype so the front end and back end agree on the special calling convention.

## Important APIs/Data Structures
The only important API is `void unprototyped();` plus the function `f(svuint8_t *ptr)` that attempts to call it with `*ptr`. The relevant data object is the dereferenced `svuint8_t`, which is intentionally used in the invalid context.

## Control Flow
Control flow is trivial: `f` performs one call expression and no further computation. The expected behavior is a compile-time error, not runtime execution.

## Dependencies
Dependencies are `arm_sve.h`, GCC’s SVE semantic checks for unprototyped calls, and DejaGNU `dg-error` matching. Includes: arm_sve.h. Directives: { dg-do compile }; unprototyped (*ptr); { dg-error {SVE type '(svuint8_t|__SVUint8_t)' cannot be passed to an unprototyped function} }

## Integration Points
This file integrates front-end type checking with the AArch64 SVE PCS restrictions. It protects the early semantic gate before code generation even starts.

## Risks
The only real risk is diagnostic wording churn. If GCC changes the spelling of the error without changing the underlying rule, the test would need an updated regex.

## Test/Build Signals
Test and build signals are compile-only execution plus an inline `dg-error` that expects rejection of SVE type passage to an unprototyped function. File directives: { dg-do compile }; unprototyped (*ptr); { dg-error {SVE type '(svuint8_t|__SVUint8_t)' cannot be passed to an unprototyped function} }

