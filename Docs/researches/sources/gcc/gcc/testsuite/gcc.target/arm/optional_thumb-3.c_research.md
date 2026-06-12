# Research: sources/gcc/gcc/testsuite/gcc.target/arm/optional_thumb-3.c

## Purpose
This `compile`-mode GCC ARM testsuite file is anchored by the source comment "Check that -marm gives an error when compiling for a Thumb-only target." and targets `optional_thumb-3.c`.

## Important APIs/Data Structures
- Diagnostic directives `/* { dg-error "target CPU does not support ARM mode" "missing error with -marm on Thumb-only targets" { target *-*-* } 0 } */` are substantive because the expected warning or error is the behavior being validated.

## Control Flow
- The source is primarily compile-time scaffolding whose control flow matters only insofar as it triggers a specific ARM backend transformation.

## Dependencies
- Target gating and build options come from directives like `/* { dg-require-effective-target arm_arch_v7em_ok } */`, `/* { dg-skip-if "-mthumb given" { *-*-* } { "-mthumb" } } */`, `/* { dg-options "-march=armv7e-m+fp -marm" } */`, which define architecture, ABI, optimization, and feature availability before GCC processes the body.

## Integration Points
- The file integrates with the DejaGnu `gcc.target/arm` harness, so its downstream consumer is the GCC test runner rather than shipping runtime code.
- Diagnostic cases integrate with GCC warning/error plumbing by asserting that the front end and ARM backend surface the expected message at compile time.

## Risks
- The case is sensitive to target gating and option defaults; changes in effective-target logic or command-line composition can silently stop exercising the intended backend path.

## Test/Build Signals
- The harness mode is `dg-do compile`.
- Build and gating signals are declared in `/* { dg-require-effective-target arm_arch_v7em_ok } */`, `/* { dg-skip-if "-mthumb given" { *-*-* } { "-mthumb" } } */`, `/* { dg-options "-march=armv7e-m+fp -marm" } */`.
- Expected diagnostics are declared with `/* { dg-error "target CPU does not support ARM mode" "missing error with -marm on Thumb-only targets" { target *-*-* } 0 } */`.
