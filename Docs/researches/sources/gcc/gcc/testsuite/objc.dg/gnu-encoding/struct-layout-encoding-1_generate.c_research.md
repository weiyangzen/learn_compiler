# Research: sources/gcc/gcc/testsuite/objc.dg/gnu-encoding/struct-layout-encoding-1_generate.c

## Purpose
This program synthesizes the many Objective-C struct-layout regression tests from a deterministic type catalog and pseudo-random selection strategy. It is the source of the generated `tNNN_main.m` files in the encoding suite.

## Important APIs/data structures
C helpers or runtime shims: `switchfiles`, `getrandll`, `subfield`, `output_FNB`, `subvalues`, `iterative_hash`, `e_hash`, `e_eq`, `e_exists`, `e_insert`, and 7 more. Important macros/constants: `NTYPES1`, `NTYPES2`, `NCTYPES2`, `NVTYPES2`, `HASH_SIZE`, `TX`.

## Control flow
Executable control flow lives in the helper functions defined here. The main routines are `switchfiles`, `getrandll`, `subfield`, `output_FNB`, `subvalues`, `iterative_hash`, `e_hash`, `e_eq`, `e_exists`, `e_insert`, and 7 more. Where a `main` routine is present, it drives the runtime check directly and aborts or exits on mismatch.

## Dependencies
Local headers: `generate-random.h`. System headers: `<limits.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<stddef.h>`.

## Integration points
The file feeds the GNU Objective-C encoding regression suite, either as a generator input, a runtime helper, or a common support header for generated tests.

## Risks
Key risks are most failures terminate immediately, which makes latent diagnostic differences easy to miss until runtime.

## Test/build signals
The comment at the top documents its standalone build mode: compile the generator together with `generate-random.c` and `generate-random_r.c`.
