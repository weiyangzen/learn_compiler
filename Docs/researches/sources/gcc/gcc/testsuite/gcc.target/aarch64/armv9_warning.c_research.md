# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/armv9_warning.c

## Purpose
This file is an acceptance test that `arm_neon.h` can be included cleanly when compiling for `-march=armv9-a` under pedantic warnings promoted to errors. The absence of any code is intentional: the header parse itself is the behavior under test.

## Important APIs/Data Structures
The only API surface is `<arm_neon.h>`. No functions or data structures are declared locally. Headers/templates referenced: `<arm_neon.h>`.

## Control Flow
Compilation succeeds or fails during preprocessing and semantic analysis of the header. There is no runtime or code-generation phase being inspected.

## Dependencies
Dependencies are the specific `-march=armv9-a -Wpedantic -Werror` options embedded in the source directives.

## Integration Points
It integrates with the public ACLE header exposure for Armv9 and guards against pedantic-mode regressions.

## Risks
The test can fail on warning churn alone, even when the header remains otherwise usable.

## Test/Build Signals
Execution mode: `/* { dg-do compile } */`. Target/options gates: `/* { dg-additional-options "-march=armv9-a -Wpedantic -Werror" } */`.
