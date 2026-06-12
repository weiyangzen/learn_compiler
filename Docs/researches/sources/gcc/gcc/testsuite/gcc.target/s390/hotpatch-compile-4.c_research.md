# Research: sources/gcc/gcc/testsuite/gcc.target/s390/hotpatch-compile-4.c

## Purpose
This negative compile-only s390 test validates diagnostics around s390 function hotpatch padding and
diagnostics; success means GCC rejects the translation unit with the expected error.

## Important APIs/Data Structures
The file is minimal; its main 'API' surface is the DejaGnu directive block and any target-specific
assembly patterns it requests.

## Control Flow
Compilation is expected to stop before execution, so any control flow only exists to trigger the
targeted parser, semantic, or backend path.

## Dependencies
Build-time gating comes from directives such as { dg-options "-O3 -mzarch -mhotpatch=0,0,0" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The main risk is accidental overfitting to one backend implementation detail while broader target
semantics evolve.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-O3 -mzarch -mhotpatch=0,0,0" }; { dg-
error "arguments to .-mhotpatch=n,m. should be non-negative integers" "" { target *-*-* } 0 }.
Expected diagnostics are part of the pass criterion, making message stability relevant.
