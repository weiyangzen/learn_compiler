# Research: sources/gcc/gcc/testsuite/gcc.target/s390/function-align1.c

## Purpose
This runtime s390 testsuite file exercises s390 function alignment directives by executing compiled
code and relying on explicit result checks or abort paths. The source drives the backend through
helper routines such as main.

## Important APIs/Data Structures
Defined functions: main. Standalone declarations/prototypes: foo1, foo2, assert. File-scope state or
declarations include void *f = &foo1, void *g = &foo2. Attributes/annotations affecting codegen:
__attribute__.

## Control Flow
Execution reaches the testcase through normal function entry, and correctness is signaled by
returning successfully or by aborting on mismatch. The translation unit defines 1 function(s), with
prominent entry points main.

## Dependencies
Includes: <assert.h>, <stdint.h>. Build-time gating comes from directives such as { dg-options "-O2
-march=z13" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
Runtime coverage is stronger semantically, but it can still hide alternate wrong-code paths if
inputs are narrow or constant.

## Test/Build Signals
DejaGnu directives present: { dg-do run }; { dg-options "-O2 -march=z13" }.
