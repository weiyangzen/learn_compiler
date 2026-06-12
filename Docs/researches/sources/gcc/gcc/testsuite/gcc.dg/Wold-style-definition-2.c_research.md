# Research: sources/gcc/gcc/testsuite/gcc.dg/Wold-style-definition-2.c

## Purpose
PR c/12466 Test for not warning about ellipsises with -Wold-style-definition. This GCC C testsuite file targets the `Wold-style-definition-2.c` warning or diagnostic scenario. The translation unit exposes 2 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-Wold-style-definition" }`.

## Important APIs/Data Structures
- Functions: `void bar1 ( ... )`; `void bar2 (int a, ... )`.

## Control Flow
Top-level control flow is carried by `bar1`, `bar2`. The interesting behavior is whether compilation remains warning-clean under the encoded flags. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Wold-style-definition" }`.

## Integration Points
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Wold-style-definition" }`.
- Success is signaled by clean compilation under the encoded warning mode with no explicit positive diagnostic markers.
