# Research: sources/gcc/gcc/testsuite/objc/execute/bf-common.h

## Purpose
This shared execute-test harness compares Objective-C runtime ivar layout against `@encode`-driven structural layout computation. It is the portable checker used by the bitfield and layout execution tests.

## Important APIs/data structures
C helpers or runtime shims: `print_ivars`, `compare_structures`, `main`.

## Control flow
Executable control flow lives in the helper functions defined here. The main routines are `print_ivars`, `compare_structures`, `main`. Where a `main` routine is present, it drives the runtime check directly and aborts or exits on mismatch.

## Dependencies
Local headers: `../../objc-obj-c++-shared/runtime.h`, `../../objc-obj-c++-shared/objc-test-suite-next-encode-assist.h`, `../../objc-obj-c++-shared/objc-test-suite-next-encode-assist-impl.h`. System headers: `<stdio.h>`, `<stdlib.h>`.

## Integration points
The file plugs directly into the shared Objective-C testsuite support layer under `objc-obj-c++-shared` and is reused by execute or runtime-compatibility tests rather than by production library code.

## Risks
Key risks are runtime-version branching can drift if platform macros change; most failures terminate immediately, which makes latent diagnostic differences easy to miss until runtime.

## Test/build signals
As a header, it is validated indirectly by the tests that include it.
