# Research: sources/gcc/gcc/testsuite/gcc.target/arm/optional_thumb-1.c

## Purpose
This `compile`-mode GCC ARM testsuite file is anchored by the source comment "Check that -mthumb is not needed when compiling for a Thumb-only target." and targets `optional_thumb-1.c`.

## Important APIs/Data Structures
- The substantive surface is the combination of the test functions and the surrounding DejaGnu directives that constrain ARM-specific compilation behavior.

## Control Flow
- The source is primarily compile-time scaffolding whose control flow matters only insofar as it triggers a specific ARM backend transformation.

## Dependencies
- Target gating and build options come from directives like `/* { dg-skip-if "-marm/-mthumb/-march/-mcpu given" { *-*-* } { "-marm" "-mthumb" "-march=*" "-mcpu=*" } } */`, `/* { dg-options "-march=armv6-m -mfloat-abi=soft" } */`, which define architecture, ABI, optimization, and feature availability before GCC processes the body.

## Integration Points
- The file integrates with the DejaGnu `gcc.target/arm` harness, so its downstream consumer is the GCC test runner rather than shipping runtime code.

## Risks
- The case is sensitive to target gating and option defaults; changes in effective-target logic or command-line composition can silently stop exercising the intended backend path.

## Test/Build Signals
- The harness mode is `dg-do compile`.
- Build and gating signals are declared in `/* { dg-skip-if "-marm/-mthumb/-march/-mcpu given" { *-*-* } { "-marm" "-mthumb" "-march=*" "-mcpu=*" } } */`, `/* { dg-options "-march=armv6-m -mfloat-abi=soft" } */`.
