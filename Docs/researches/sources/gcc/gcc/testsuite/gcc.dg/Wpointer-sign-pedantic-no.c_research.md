# Research: sources/gcc/gcc/testsuite/gcc.dg/Wpointer-sign-pedantic-no.c

## Purpose
This is from PR c/25892.  See Wpointer-sign.c for more details. This GCC C testsuite file targets the `Wpointer-sign-pedantic-no.c` warning or diagnostic scenario. The translation unit exposes 1 top-level function definition that create the warning trigger. Its behavior is gated by `{ dg-options "-Wno-pointer-sign -pedantic" }`.

## Important APIs/Data Structures
- Functions: `void bar(long* lp)`.
- External declarations: `void foo(unsigned long* ulp);`.

## Control Flow
Top-level control flow is carried by `bar`. The interesting behavior is whether compilation remains warning-clean under the encoded flags. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Compiler mode: `{ dg-options "-Wno-pointer-sign -pedantic" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Build flags: `{ dg-options "-Wno-pointer-sign -pedantic" }`.
- Success is signaled by clean compilation under the encoded warning mode with no explicit positive diagnostic markers.
