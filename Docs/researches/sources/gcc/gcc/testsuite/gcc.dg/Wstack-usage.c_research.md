# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstack-usage.c

## Purpose
PR 90983/manual documents `-Wno-stack-usage` flag, but it is unrecognized This GCC C testsuite file targets the `Wstack-usage.c` warning or diagnostic scenario. The translation unit exposes 1 top-level function definition that create the warning trigger. Its behavior is gated by `{ dg-options "-Wall -Wstack-usage=123 -Wno-stack-usage" }`.

## Important APIs/Data Structures
- Functions: `void g (int n)`.
- External declarations: `void f (void*);`.

## Control Flow
Top-level control flow is carried by `g`. The interesting behavior is whether compilation remains warning-clean under the encoded flags. Relevant source constructs include if/else conditionals.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Wall -Wstack-usage=123 -Wno-stack-usage" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Wall -Wstack-usage=123 -Wno-stack-usage" }`.
- Success is signaled by clean compilation under the encoded warning mode with no explicit positive diagnostic markers.
