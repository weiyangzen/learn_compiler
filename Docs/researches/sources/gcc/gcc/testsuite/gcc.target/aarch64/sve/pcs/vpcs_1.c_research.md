# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/vpcs_1.c

## Purpose
This negative compile test ensures the `aarch64_vector_pcs` attribute is rejected on function types that already involve SVE arguments. Its purpose is to stop users from requesting an incompatible PCS combination and to guarantee the front end diagnoses it early.

## Important APIs/Data Structures
Important declarations are `f1`, `f2`, `f3`, and typedef `f4`, each of which applies `aarch64_vector_pcs` to a function type containing an SVE argument such as `__SVBool_t` or `__SVInt8_t`.

## Control Flow
There is no runtime path. The file is a sequence of declarations and one empty definition whose sole expected effect is diagnostic emission.

## Dependencies
Dependencies are GCC attribute semantic checks for AArch64, builtin SVE type names, and DejaGNU `dg-error` matching. Includes: No explicit include beyond built-in front-end support.. Directives: { dg-do compile }; __attribute__ ((aarch64_vector_pcs)) void f1 (__SVBool_t); { dg-error {the 'aarch64_vector_pcs' attribute cannot be applied to an SVE function type} }; __attribute__ ((aarch64_vector_pcs)) void f2 (__SVInt8_t s8) {} { dg-error {the 'aarch64_vector_pcs' attribute cannot be applied to an SVE function type} }; __attribute__ ((aarch64_vector_pcs)) void (*f3) (__SVInt16_t); { dg-error {the 'aarch64_vector_pcs' attribute cannot be applied to an SVE function type} }; typedef __attribute__ ((aarch64_vector_pcs)) void (*f4) (__SVInt32_t); { dg-error {the 'aarch64_vector_pcs' attribute cannot be applied to an SVE function type} }

## Integration Points
This test integrates attribute parsing with the SVE PCS rule set. It guards the front-end rejection path before any ABI-lowering logic can produce nonsense code.

## Risks
As with other negative tests, the main maintenance risk is wording drift in the diagnostic rather than semantic drift in the rule. If the message changes, the inline regexes must change too.

## Test/Build Signals
Test signals are compile-only execution and four inline `dg-error` expectations that all reference the same incompatible attribute rule. File directives: { dg-do compile }; __attribute__ ((aarch64_vector_pcs)) void f1 (__SVBool_t); { dg-error {the 'aarch64_vector_pcs' attribute cannot be applied to an SVE function type} }; __attribute__ ((aarch64_vector_pcs)) void f2 (__SVInt8_t s8) {} { dg-error {the 'aarch64_vector_pcs' attribute cannot be applied to an SVE function type} }; __attribute__ ((aarch64_vector_pcs)) void (*f3) (__SVInt16_t); { dg-error {the 'aarch64_vector_pcs' attribute cannot be applied to an SVE function type} }; typedef __attribute__ ((aarch64_vector_pcs)) void (*f4) (__SVInt32_t); { dg-error {the 'aarch64_vector_pcs' attribute cannot be applied to an SVE function type} }

