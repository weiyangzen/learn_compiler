# Research: sources/gcc/gcc/testsuite/gcc.target/s390/hotpatch-compile-13.c

## Purpose
This negative compile-only s390 test validates diagnostics around s390 function hotpatch padding and
diagnostics; success means GCC rejects the translation unit with the expected error. The source
drives the backend through helper routines such as hp1.

## Important APIs/Data Structures
Defined functions: hp1. Standalone declarations/prototypes: printf. Attributes/annotations affecting
codegen: __attribute__.

## Control Flow
Compilation is expected to stop before execution, so any control flow only exists to trigger the
targeted parser, semantic, or backend path. The translation unit defines 1 function(s), with
prominent entry points hp1.

## Dependencies
Includes: <stdio.h>. Build-time gating comes from directives such as { dg-options "-O3 -mzarch
-mhotpatch=1000000,1000000" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The main risk is accidental overfitting to one backend implementation detail while broader target
semantics evolve.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-O3 -mzarch -mhotpatch=1000000,1000000"
}; { /* { dg-error " requested .hotpatch. attribute is not a comma separated pair" }; { /* { dg-
error " requested .hotpatch. attribute is not a comma separated pair" }. Expected diagnostics are
part of the pass criterion, making message stability relevant.
