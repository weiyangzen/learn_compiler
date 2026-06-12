# Research: sources/gcc/gcc/testsuite/gcc.target/s390/bitint-2.c

## Purpose
This runtime s390 testsuite file exercises s390 _BitInt code generation and ABI by executing
compiled code and relying on explicit result checks or abort paths. The source drives the backend
through helper routines such as bitint65_zero_extend, bitint65_sign_extend, main.

## Important APIs/Data Structures
Defined functions: bitint65_zero_extend, bitint65_sign_extend, main. Standalone
declarations/prototypes: static_assert, bitint65_zero_extend, bitint65_sign_extend. Target or
libc/compiler builtins used here include __builtin_abort, __builtin_memcmp. Attributes/annotations
affecting codegen: noipa.

## Control Flow
Execution reaches the testcase through normal function entry, and correctness is signaled by
returning successfully or by aborting on mismatch. The translation unit defines 3 function(s), with
prominent entry points bitint65_zero_extend, bitint65_sign_extend, main. Visible branching/loop
structure includes 2 `if` occurrence(s). Return statements appear 1 time(s), which is typical for
concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-std=c23" }. Successful compilation
also depends on the backend exposing the referenced builtin entry points and target feature sets.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source. Runtime variants integrate with the simulator or
execution environment by using abort-based pass/fail signaling.

## Risks
Runtime coverage is stronger semantically, but it can still hide alternate wrong-code paths if
inputs are narrow or constant. Backend builtin renaming or altered expansion semantics would
invalidate the intended coverage quickly.

## Test/Build Signals
DejaGnu directives present: { dg-do run { target bitint } }; { dg-options "-std=c23" }. Runtime
failure is reported through `abort`, so an exit without abort is the success condition.
