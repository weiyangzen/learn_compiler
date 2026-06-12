# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict-24.c

## Purpose
PR tree-optimization/105604  - ICE: in tree_to_shwi with vla in struct and sprintf This GCC C testsuite file targets the `Wrestrict-24.c` warning or diagnostic scenario. The translation unit exposes 1 top-level function definition that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wall -Wrestrict" }`.

## Important APIs/Data Structures
- Functions: `void test (void)`.
- External declarations: `extern int sprintf (char*, const char*, ...);`; `extern void* sink (void*, ...);`.
- Data structures: `struct { long users; long size; char *data; }`.
- Key globals or file-scope declarations: `* main_trans;`; `void *main___trans_tmp_1;`; `int users = 0;`.

## Control Flow
Top-level control flow is carried by `test`. The interesting behavior is whether compilation remains warning-clean under the encoded flags. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wall -Wrestrict" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wall -Wrestrict" }`.
- Success is signaled by clean compilation under the encoded warning mode with no explicit positive diagnostic markers.
