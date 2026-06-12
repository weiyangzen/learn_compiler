# Research: sources/gcc/gcc/testsuite/gcc.dg/stackprotectexplicit1.c

## Purpose
Confirms that `-fstack-protector-explicit` honors the `stack_protect` attribute and routes an overflow to `__stack_chk_fail`.

## Important APIs/Data Structures
Local helpers/functions under test: `__stack_chk_fail`, `__attribute__`. Headers used directly in the file: `stdlib.h`.

## Control Flow
Execution path: the harness compiles and runs the file, and success is determined by returning normally while any mismatch calls `abort`/`__builtin_abort` or intentionally triggers a protected failure path.

## Dependencies
Source-level dependencies are limited to `stdlib.h`. Target gating matters: /* { dg-require-effective-target fstack_protector } */ The compiler-option contract is explicit in the file, e.g. /* { dg-options "-fstack-protector-explicit" } */

## Integration Points
Primary integration point: the compiler subsystem named by the DG options and expected diagnostics in this file.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct. Portability risk is explicit because many expectations depend on target features, endianness, pointer size, alignment rules, or backend-specific frame layout.

## Test/Build Signals
Key directives: /* { dg-do run } */ /* { dg-options "-fstack-protector-explicit" } */ /* { dg-require-effective-target fstack_protector } */
