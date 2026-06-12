# Research: sources/gcc/gcc/testsuite/gcc.target/s390/flogr-1.c

## Purpose
This runtime s390 testsuite file exercises s390 find-leftmost-one/rightmost-zero lowering by
executing compiled code and relying on explicit result checks or abort paths. The source drives the
backend through helper routines such as pow2_ceil_u32, test_pow2_ceil_u32, main.

## Important APIs/Data Structures
Defined functions: pow2_ceil_u32, test_pow2_ceil_u32, main. Standalone declarations/prototypes:
assert, die, test_pow2_ceil_u32. File-scope state or declarations include int msb_on_index, unsigned
i. Target or libc/compiler builtins used here include __builtin_abort, __builtin_clz.
Attributes/annotations affecting codegen: __attribute__.

## Control Flow
Execution reaches the testcase through normal function entry, and correctness is signaled by
returning successfully or by aborting on mismatch. The translation unit defines 3 function(s), with
prominent entry points pow2_ceil_u32, test_pow2_ceil_u32, main. Visible branching/loop structure
includes 3 `if` occurrence(s), 1 `for` occurrence(s). Return statements appear 3 time(s), which is
typical for concise backend probes.

## Dependencies
Includes: <stdint.h>, <assert.h>. Build-time gating comes from directives such as { dg-options "-O2
-funroll-loops -march=z9-109" }; { dg-require-effective-target stdint_types }. Successful
compilation also depends on the backend exposing the referenced builtin entry points and target
feature sets.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source. Runtime variants integrate with the simulator or
execution environment by using abort-based pass/fail signaling.

## Risks
Runtime coverage is stronger semantically, but it can still hide alternate wrong-code paths if
inputs are narrow or constant. Backend builtin renaming or altered expansion semantics would
invalidate the intended coverage quickly.

## Test/Build Signals
DejaGnu directives present: { dg-do run }; { dg-options "-O2 -funroll-loops -march=z9-109" }; { dg-
require-effective-target stdint_types }. Runtime failure is reported through `abort`, so an exit
without abort is the success condition.
