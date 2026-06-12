# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-setup-double.c

## Purpose
This file instantiates `vec-setup.h` for a specific scalar type so the shared two-element VSX setup/extract harness runs with either `double` elements or integral doubleword elements.

## Important APIs/Data Structures
- Macro/configuration surface: `DO_DOUBLE=#include "vec-setup.h"`.
- The harness also relies on endianness macros such as `INIT_ORDER`, `ELEMENT_ORDER`, and `ENDIAN` to keep semantic expectations stable across big-endian and little-endian configurations.

## Control Flow
The `.c` wrapper only selects the element type and then includes `vec-setup.h`, so the effective control flow is the header-defined `main` and helper set.

## Dependencies
- Headers included directly by this file: `vec-setup.h`.
- Effective-target gates: `/* { dg-require-effective-target vsx_hw } */`.
- Target/compiler options: `/* { dg-options "-O2 -mvsx" } */`.
- The file depends on a sibling helper header to contribute most of the function bodies seen by GCC during compilation.

## Integration Points
It is a wrapper around `vec-setup.h`, which centralizes the reusable VSX setup/extract validation logic. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures. Runnable variants use `abort` on the first mismatch, which is precise but gives minimal diagnostics unless the optional debug prints are enabled in the source. Because shared headers hide most of the behavior, a local change can silently affect many sibling tests at once.

## Test/Build Signals
- `/* { dg-do run } */`
- `/* { dg-require-effective-target vsx_hw } */`
- `/* { dg-options "-O2 -mvsx" } */`
