# Research: sources/gcc/gcc/testsuite/gcc.target/arm/pac-14.c

## Purpose
This `run`-mode GCC ARM testsuite file is anchored by the source comment "Testing PACBTI multilibs matches without mve float." and targets `pac-14.c`. It validates pointer-authentication and branch-protection code generation by compiling or running a minimal function shape and checking the resulting prologue/epilogue sequences. The file self-validates with `abort()` or return status once the generated code executes.

## Important APIs/Data Structures
- Headers `#include "pac.h"` provide the intrinsic declarations, helper definitions, or feature macros the file depends on.

## Control Flow
- The source is primarily compile-time scaffolding whose control flow matters only insofar as it triggers a specific ARM backend transformation.

## Dependencies
- Header dependencies are `#include "pac.h"`.
- Target gating and build options come from directives like `/* { dg-require-effective-target arm_pacbti_hw } */`, `/* { dg-skip-if "need fp instructions" { *-*-* } { "" } { "-mfloat-abi=hard" } } */`, `/* { dg-options "-mcpu=unset -march=armv8.1-m.main+mve+fp.dp+pacbti -mbranch-protection=standard -mthumb -mfloat-abi=hard" } */`, which define architecture, ABI, optimization, and feature availability before GCC processes the body.
- PAC coverage depends on architectures and toolchain components that accept authenticated return instructions and the selected `-mbranch-protection` mode.

## Integration Points
- The file integrates with the DejaGnu `gcc.target/arm` harness, so its downstream consumer is the GCC test runner rather than shipping runtime code.
- Run-mode cases also integrate with the execution harness: the produced binary must run correctly on a target or simulator that satisfies the effective-target checks.

## Risks
- The case is sensitive to target gating and option defaults; changes in effective-target logic or command-line composition can silently stop exercising the intended backend path.
- PAC expectations can age badly if the ABI or preferred prologue/epilogue sequence evolves, because these tests often assume exact authenticated-return shapes.
- Runtime checks usually cover one narrow operand pattern, so they may miss adjacent corner cases that trigger a different lowering decision.

## Test/Build Signals
- The harness mode is `dg-do run`.
- Build and gating signals are declared in `/* { dg-require-effective-target arm_pacbti_hw } */`, `/* { dg-skip-if "need fp instructions" { *-*-* } { "" } { "-mfloat-abi=hard" } } */`, `/* { dg-options "-mcpu=unset -march=armv8.1-m.main+mve+fp.dp+pacbti -mbranch-protection=standard -mthumb -mfloat-abi=hard" } */`.
- At execution time, the produced binary must return the expected status under the testsuite harness.
