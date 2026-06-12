# Research: sources/gcc/gcc/testsuite/gcc.target/s390/bswap-1.c

## Purpose
This compile-only s390 test focuses on s390 byte-swap lowering and uses testsuite directives to
verify backend behavior instead of program output. The source drives the backend through helper
routines such as foo64a, foo64b, foo64c, foo32a.

## Important APIs/Data Structures
Defined functions: foo64a, foo64b, foo64c, foo32a, foo32b, foo32c. Standalone
declarations/prototypes: __builtin_bswap64, __builtin_bswap32. File-scope state or declarations
include uint64_t u64, uint32_t u32, uint16_t u16. Target or libc/compiler builtins used here include
__builtin_bswap32, __builtin_bswap64.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 6 function(s), with prominent entry points
foo64a, foo64b, foo64c, foo32a, foo32b. Return statements appear 4 time(s), which is typical for
concise backend probes.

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
{ scan-assembler-times "lrvgr\t%r2,%r2" 1 { target lp64 } } }; { dg-final { scan-assembler-times
"lrvg\t%r2,\[0-9\]+\\(%r\[0-9\]*\\)" 1 { target lp64 } } }; { dg-final { scan-assembler-times
"strvg\t%r2,\[0-9\]+\\(%r\[0-9\]*\\)" 1 { target lp64 } } }; { dg-final { scan-assembler-times
"lrvr\t%r2,%r2" 1 } }; { dg-final { scan-assembler-times "lrv\t%r2,\[0-9\]+\\(%r\[0-9\]*\\)" 1 } };
{ dg-final { scan-assembler-times "strv\t%r2,\[0-9\]+\\(%r\[0-9\]*\\)" 1 } }.
