# Research: sources/gcc/gcc/testsuite/gcc.target/s390/hotpatch-compile-12.c

## Purpose
This negative compile-only s390 test validates diagnostics around s390 function hotpatch padding and
diagnostics; success means GCC rejects the translation unit with the expected error.

## Important APIs/Data Structures
File-scope state or declarations include int a. Attributes/annotations affecting codegen:
__attribute__.

## Control Flow
Compilation is expected to stop before execution, so any control flow only exists to trigger the
targeted parser, semantic, or backend path. Return statements appear 1 time(s), which is typical for
concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-O3 -mzarch" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The main risk is accidental overfitting to one backend implementation detail while broader target
semantics evolve.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-O3 -mzarch" }; { /* { dg-error
"attribute is not a comma separated pair of non-negative integer constants or too large" }. Expected
diagnostics are part of the pass criterion, making message stability relevant.
