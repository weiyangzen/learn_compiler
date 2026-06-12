# Research: sources/gcc/gcc/testsuite/gcc.dg/Wshadow-local-3.c

## Purpose
This GCC C testsuite file targets the `Wshadow-local-3.c` warning or diagnostic scenario. The translation unit exposes 1 top-level function definition that create the warning trigger. Its behavior is gated by `{ dg-options "-Wno-shadow" }`.

## Important APIs/Data Structures
- Functions: `void func()`.

## Control Flow
Top-level control flow is carried by `func`. The interesting behavior is whether compilation remains warning-clean under the encoded flags. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Wno-shadow" }`.

## Integration Points
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Wno-shadow" }`.
- Success is signaled by clean compilation under the encoded warning mode with no explicit positive diagnostic markers.
