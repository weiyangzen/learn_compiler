# Research: sources/gcc/gcc/testsuite/gcc.dg/Woverride-init-side-effects-2.c

## Purpose
PR c/64918 This GCC C testsuite file targets the `Woverride-init-side-effects-2.c` warning or diagnostic scenario. The translation unit exposes 1 top-level function definition that create the warning trigger. Its behavior is gated by `{ dg-options "-Wno-override-init-side-effects" }`.

## Important APIs/Data Structures
- Functions: `void foo (int i)`.
- Data structures: `struct S { int m, n; };`; `union U { short s; long int l; };`.

## Control Flow
Top-level control flow is carried by `foo`. The interesting behavior is whether compilation remains warning-clean under the encoded flags. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Wno-override-init-side-effects" }`.

## Integration Points
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Wno-override-init-side-effects" }`.
- Success is signaled by clean compilation under the encoded warning mode with no explicit positive diagnostic markers.
