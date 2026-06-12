# Research: sources/gcc/gcc/testsuite/gcc.target/s390/float16-1-2.h

## Purpose
This header-backed s390 helper encapsulates reusable code for s390 _Float16 ABI and code generation,
so companion tests can include it without repeating ABI-sensitive logic. The source drives the
backend through helper routines such as fpr_to_gpr, gpr_to_fpr, load_into_fpr, load_into_gpr.

## Important APIs/Data Structures
Defined functions: fpr_to_gpr, gpr_to_fpr, load_into_fpr, load_into_gpr, store. Standalone
declarations/prototypes: __builtin_memcpy. File-scope state or declarations include unsigned short
y, _Float16 y, _Float16 xx = *x, *x = y. Target or libc/compiler builtins used here include
__builtin_memcpy. Because this file is a header, the exported helper routines are designed to be
consumed by neighboring translation units rather than linked alone.

## Control Flow
Control flow is distributed across small helper routines; each function is intended to be inlined or
called by a separate testcase. The translation unit defines 5 function(s), with prominent entry
points fpr_to_gpr, gpr_to_fpr, load_into_fpr, load_into_gpr, store. Return statements appear 4
time(s), which is typical for concise backend probes.

## Dependencies
Successful compilation also depends on the backend exposing the referenced builtin entry points and
target feature sets.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
Backend builtin renaming or altered expansion semantics would invalidate the intended coverage
quickly.

## Test/Build Signals
