# Research: sources/gcc/gcc/testsuite/gcc.dg/Wreturn-type3.c

## Purpose
Verify that attribute noreturn on global and local function declarations is merged. This GCC C testsuite file targets the `Wreturn-type3.c` warning or diagnostic scenario. The translation unit exposes 6 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-Wall" }`.

## Important APIs/Data Structures
- Functions: `int fnr_local_local (void)`; `int gnr_local_local (void)`; `int fnr_local_global (void)`; `int gnr_local_global (void)`; `int fnr_global_local (void)`; `int gnr_global_local (void)`.
- External declarations: `void fnr2 (void);`; `__attribute__ ((noreturn)) void fnr3 (void);`.
- GCC attributes are part of the test surface and influence inlining, nonnull contracts, or warning suppression paths where present.

## Control Flow
Top-level control flow is carried by `fnr_local_local`, `gnr_local_local`, `fnr_local_global`, `gnr_local_global`, `fnr_global_local`, `gnr_global_local`. The interesting behavior is whether compilation remains warning-clean under the encoded flags. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Wall" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Wall" }`.
- Success is signaled by clean compilation under the encoded warning mode with no explicit positive diagnostic markers.
