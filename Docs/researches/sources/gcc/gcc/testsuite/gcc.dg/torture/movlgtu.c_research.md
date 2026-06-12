# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/movlgtu.c

## Purpose
This file is a conditional-move style scalar compare test in GCC's `gcc.dg/torture` testsuite. It is exercised in `run` mode. It checks signed greater-than selection by routing several edge comparisons through a noinline helper and validating the chosen result at runtime.

## Important APIs/data structures
Defined entrypoints/helpers: main. Named data structures include typedefs int_t. Compiler attributes in play: noinline. Important called APIs: movlgtu.

## Control flow
The main definitions are main. `main` acts as the test harness entrypoint. The test uses conditional checks to distinguish correct and regressed code generation paths.

## Dependencies
The file is mostly self-contained and relies primarily on the GCC testsuite harness rather than project-local libraries.

## Integration points
The file plugs into the GCC DejaGnu testsuite through `dg-*` directives embedded in comments. A successful run means the generated binary executes the embedded oracle without aborting.

## Risks
Attribute-sensitive behavior is central here; changes in how GCC interprets noinline could invalidate the regression signal.

## Test/build signals
Key DejaGnu/build signals are `dg-do`: run.
