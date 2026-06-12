# Research: sources/gcc/gcc/testsuite/gcc.target/s390/TI-constants-lra.c

## Purpose
This compile-only s390 test focuses on target-specific code generation or ABI behavior and uses
testsuite directives to verify backend behavior instead of program output. The source drives the
backend through helper routines such as a, b, c, d.

## Important APIs/Data Structures
Defined functions: a, b, c, d, e, f, g, h. Standalone declarations/prototypes: return.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 9 function(s), with prominent entry points a, b,
c, d, e. Return statements appear 9 time(s), which is typical for concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-O3" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
Compile-only coverage can miss runtime miscompiles or ABI breakage if assembly shape still matches
the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile { target int128 } }; { dg-options "-O3" }.
