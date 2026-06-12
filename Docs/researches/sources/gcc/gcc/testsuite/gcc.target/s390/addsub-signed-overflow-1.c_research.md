# Research: sources/gcc/gcc/testsuite/gcc.target/s390/addsub-signed-overflow-1.c

## Purpose
This runtime s390 testsuite file exercises s390 signed overflow builtins by executing compiled code
and relying on explicit result checks or abort paths.

## Important APIs/Data Structures
Standalone declarations/prototypes: __builtin_sadd_overflow, __builtin_ssub_overflow,
__builtin_saddl_overflow, __builtin_ssubl_overflow, __builtin_saddll_overflow,
__builtin_ssubll_overflow. File-scope state or declarations include int ret = 0, int result, long
lresult, long long llresult. Target or libc/compiler builtins used here include __builtin_abort,
__builtin_sadd_overflow, __builtin_saddl_overflow, __builtin_saddll_overflow,
__builtin_ssub_overflow, __builtin_ssubl_overflow, __builtin_ssubll_overflow. Attributes/annotations
affecting codegen: __attribute__.

## Control Flow
Execution reaches the testcase through normal function entry, and correctness is signaled by
returning successfully or by aborting on mismatch. Visible branching/loop structure includes 1 `if`
occurrence(s). Return statements appear 7 time(s), which is typical for concise backend probes.

## Dependencies
Includes: <stddef.h>, <limits.h>. Build-time gating comes from directives such as { dg-options "-O3
-march=z13 -mzarch --save-temps" }. Successful compilation also depends on the backend exposing the
referenced builtin entry points and target feature sets.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source. Runtime variants integrate with the simulator or
execution environment by using abort-based pass/fail signaling.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Runtime coverage is stronger semantically, but it can
still hide alternate wrong-code paths if inputs are narrow or constant. Backend builtin renaming or
altered expansion semantics would invalidate the intended coverage quickly.

## Test/Build Signals
DejaGnu directives present: { dg-do run }; { dg-options "-O3 -march=z13 -mzarch --save-temps" }; {
dg-final { scan-assembler-not "\tcr" } }; { dg-final { scan-assembler-not "\txr" } }; { dg-final {
scan-assembler-not "\tnr" } }; { dg-final { scan-assembler-not "\tcgr" } }; { dg-final { scan-
assembler-not "\txgr" } }; { dg-final { scan-assembler-not "\tngr" } }. Runtime failure is reported
through `abort`, so an exit without abort is the success condition. The file contains negative
assembly assertions, so forbidden patterns are as important as required ones.
