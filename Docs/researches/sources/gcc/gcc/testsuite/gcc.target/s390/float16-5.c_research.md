# Research: sources/gcc/gcc/testsuite/gcc.target/s390/float16-5.c

## Purpose
This runtime s390 testsuite file exercises s390 _Float16 ABI and code generation by executing
compiled code and relying on explicit result checks or abort paths. The source drives the backend
through helper routines such as fn_truncate, fn_extend.

## Important APIs/Data Structures
Defined functions: fn_truncate, fn_extend. Standalone declarations/prototypes: feclearexcept,
assert, __builtin_printf, __builtin_memcpy. Preprocessor helpers/macros: _GNU_SOURCE, fn_truncate,
fn_extend, test_truncate_nan, test_truncate_inexact_overflow, test_truncate_inexact_underflow,
test_extend. Target or libc/compiler builtins used here include __builtin_memcpy, __builtin_nan,
__builtin_nanf16, __builtin_nans, __builtin_nansf16, __builtin_printf. Attributes/annotations
affecting codegen: noipa.

## Control Flow
Execution reaches the testcase through normal function entry, and correctness is signaled by
returning successfully or by aborting on mismatch. The translation unit defines 2 function(s), with
prominent entry points fn_truncate, fn_extend. Return statements appear 3 time(s), which is typical
for concise backend probes.

## Dependencies
Includes: <assert.h>, <fenv.h>, <math.h>. Build-time gating comes from directives such as { dg-
options "-O2 -fsignaling-nans -save-temps" }. Successful compilation also depends on the backend
exposing the referenced builtin entry points and target feature sets.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Runtime coverage is stronger semantically, but it can
still hide alternate wrong-code paths if inputs are narrow or constant. Backend builtin renaming or
altered expansion semantics would invalidate the intended coverage quickly.

## Test/Build Signals
DejaGnu directives present: { dg-do run { target float16 } }; { dg-options "-O2 -fsignaling-nans
-save-temps" }; { dg-final { scan-assembler-times "brasl\t%r14,__dpd_truncsdhf@PLT" 1 } }; { dg-
final { scan-assembler-times "brasl\t%r14,__dpd_truncddhf@PLT" 1 } }; { dg-final { scan-assembler-
times "brasl\t%r14,__dpd_trunctdhf@PLT" 1 } }; { dg-final { scan-assembler-times
"brasl\t%r14,__dpd_extendhfsd@PLT" 1 } }; { dg-final { scan-assembler-times
"brasl\t%r14,__dpd_extendhfdd@PLT" 1 } }; { dg-final { scan-assembler-times
"brasl\t%r14,__dpd_extendhftd@PLT" 1 } }.
