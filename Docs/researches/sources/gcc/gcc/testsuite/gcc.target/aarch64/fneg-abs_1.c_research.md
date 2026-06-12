# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/fneg-abs_1.c

## Purpose
Covers AArch64 floating-point instruction selection and algebraic combining, using compact kernels to verify specific negation, rounding, reciprocal-estimate, or fused-operation code generation. Top intent comments: ** t1: ** orr v[0-9]+.2s, #128, lsl #24 ** ret, ** t2: ** orr v[0-9]+.4s, #128, lsl #24 ** ret, ** t3: ** movi v[0-9]+.4s, 0 ** fneg v[0-9]+.2d, v[0-9]+.2d ** orr v[0-9]+.16b, v[0-9]+.16b, v[0-9]+.16b ** ret. Declared DejaGnu modes: compile }.

## Important APIs/data structures
Functions/call targets: t1, vneg_f32, t2, vnegq_f32, t3, vnegq_f64. Pragmas affecting optimization shape: #pragma GCC target "+nosve". AArch64-specific API/instruction vocabulary visible in the source: arm_neon.h.

## Control flow
The file is compile-oriented: one or more small wrappers are emitted specifically to make GCC choose a particular instruction, symbol shape, or attribute expansion that DejaGnu can inspect afterward. The file contains 3 explicit return statement(s).

## Dependencies
Direct includes: <arm_neon.h>. Required effective targets: none. IFUNC harness requirements: none. Additional compiler/target options: -O3. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: compile }. Skip/xfail conditions: none. Key `dg-final` scans: **. Expected diagnostics/messages: none.

## Risks
Assembler-string coupling is brittle: harmless instruction scheduling, register allocation, alias spelling, or pattern-format changes can fail the test even when user-visible behavior is still correct.

## Test/build signals
Primary harness mode: compile }. Effective-target gates: none. IFUNC requirements: none. Extra build flags: -O3. The file contains 1 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
