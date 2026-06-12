# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict-2.c

## Purpose
Test to verify that the temporary doesn't trigger a bogus -Warray-bounds warning.  Distilled from libat_exchange_large_inplace in libatomic/gexch.c. This GCC C testsuite file targets the `Wrestrict-2.c` warning or diagnostic scenario. The translation unit exposes 1 top-level function definition that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wall" }`.

## Important APIs/Data Structures
- Functions: `void libat_exchange_large_inplace (size_t n, void *mptr, void *vptr)`.
- External declarations: `extern void *memcpy (void*, const void*, size_t);`.
- Typedefs: `typedef typeof (sizeof 0) size_t;`.

## Control Flow
Top-level control flow is carried by `libat_exchange_large_inplace`. The interesting behavior is whether compilation remains warning-clean under the encoded flags. Relevant source constructs include for-loops.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wall" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wall" }`.
- Success is signaled by clean compilation under the encoded warning mode with no explicit positive diagnostic markers.
