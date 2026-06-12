# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/fp8_scalar_typecheck_1.c

## Purpose
Exercises the emerging AArch64 FP8 scalar type surface, focusing on acceptance or rejection of language-level conversions and on the compiler’s handling of `mfloat8_t` declarations. Top intent comments: Test that there is no conversion between ints and mfloat8_t., Initialisation, Assignments.. Declared DejaGnu modes: assemble }.

## Important APIs/data structures
Functions/call targets: invalid_from_fp8, invalid_to_fp8, foo1, foo2, footest, extern_fn1, extern_fn2, extern_fn3, extern_fn4, extern_fn5, extern_fn6. File-scope state and declaration anchors: glob_fp8, is_an_int, is_a_uint8, is_an_int8, is_a_short_int, is_a_float, is_a_double, uint8_ptr. Named types and aggregates: array_type, some_other_type, struct1, union1. AArch64-specific API/instruction vocabulary visible in the source: arm_neon.h, mfloat8_t.

## Control flow
The control flow is intentionally secondary to the diagnostic trigger: the file declares or writes just enough code to force parsing, overload resolution, type checking, or attribute merging down the path that should emit the expected messages. The file contains 5 explicit return statement(s).

## Dependencies
Direct includes: <arm_neon.h>, <stdint.h>. Required effective targets: none. IFUNC harness requirements: none. Additional compiler/target options: -O1 -march=armv9.4-a+fp8. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: assemble }. Skip/xfail conditions: none. Key `dg-final` scans: none. Expected diagnostics/messages: invalid conversion to type 'mfloat8_t', invalid conversion from type 'mfloat8_t'.

## Risks
Diagnostic tests depend on message wording and exact front-end merge behavior, which makes them vulnerable to churn in parser phrasing or attribute validation ordering. ACLE type-system and intrinsic tests can age quickly as the architecture extensions evolve, especially when lane bounds, accepted conversions, or feature names are revised.

## Test/build signals
Primary harness mode: assemble }. Effective-target gates: none. IFUNC requirements: none. Extra build flags: -O1 -march=armv9.4-a+fp8. The file contains 0 `dg-final` postconditions, 0 warning directives, 125 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
