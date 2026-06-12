# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/parm-coalesce.c

## Purpose
This file is a parameter coalescing regression test in GCC's `gcc.dg/torture` testsuite. It is exercised in `run` mode. It runs two variants of a parameter overwrite pattern to ensure register or stack coalescing does not lose the still-live argument value.

## Important APIs/data structures
Defined entrypoints/helpers: main. Compiler attributes in play: noinline, noclone. Important called APIs: foo, bar, abort.

## Control flow
The main definitions are main. `main` acts as the test harness entrypoint. The test uses conditional checks to distinguish correct and regressed code generation paths. Failures are reported by calling `abort` or `__builtin_abort`, which makes the test self-checking under `dg-do run`.

## Dependencies
Direct includes: <stdlib.h>.

## Integration points
The file plugs into the GCC DejaGnu testsuite through `dg-*` directives embedded in comments. A successful run means the generated binary executes the embedded oracle without aborting.

## Risks
Attribute-sensitive behavior is central here; changes in how GCC interprets noinline, noclone could invalidate the regression signal.

## Test/build signals
Key DejaGnu/build signals are `dg-do`: run.
