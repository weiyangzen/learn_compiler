# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstring-literal-comparison-4.c

## Purpose
PR c/7776 This GCC C testsuite file targets the `Wstring-literal-comparison-4.c` warning or diagnostic scenario. The translation unit exposes 5 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-Wall -Wno-address" }`.

## Important APIs/Data Structures
- Functions: `int test1(char *ptr)`; `int test2()`; `int test3()`; `int test4()`; `int test5()`.

## Control Flow
Top-level control flow is carried by `test1`, `test2`, `test3`, `test4`, `test5`. The interesting behavior is whether compilation remains warning-clean under the encoded flags. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Wall -Wno-address" }`.

## Integration Points
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Wall -Wno-address" }`.
- Success is signaled by clean compilation under the encoded warning mode with no explicit positive diagnostic markers.
