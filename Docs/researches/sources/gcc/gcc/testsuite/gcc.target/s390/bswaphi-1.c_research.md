# Research: sources/gcc/gcc/testsuite/gcc.target/s390/bswaphi-1.c

## Purpose
This compile-only s390 test focuses on s390 byte-swap lowering and uses testsuite directives to
verify backend behavior instead of program output. The source drives the backend through helper
routines such as foo16a, foo16b, foo16c.

## Important APIs/Data Structures
Defined functions: foo16a, foo16b, foo16c. Standalone declarations/prototypes: __builtin_bswap16.
File-scope state or declarations include uint16_t u16. Target or libc/compiler builtins used here
include __builtin_bswap16.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 3 function(s), with prominent entry points
foo16a, foo16b, foo16c. Return statements appear 2 time(s), which is typical for concise backend
probes.

## Dependencies
Includes: <stdint.h>. Build-time gating comes from directives such as { dg-options "-O3 -march=z900
-mzarch" }. Successful compilation also depends on the backend exposing the referenced builtin entry
points and target feature sets.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex. Backend builtin renaming or altered
expansion semantics would invalidate the intended coverage quickly.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-O3 -march=z900 -mzarch" }; { dg-final
{ scan-assembler-times "lrvr\t%r2,%r\[0-9\]*" 1 } }; { dg-final { scan-assembler-times
"lrvh\t%r2,0\\(%r\[0-9\]*\\)" 1 } }; { dg-final { scan-assembler-times
"strvh\t%r2,0\\(%r\[0-9\]*\\)" 1 } }.
