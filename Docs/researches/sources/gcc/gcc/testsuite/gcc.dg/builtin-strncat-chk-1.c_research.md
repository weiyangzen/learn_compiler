# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-strncat-chk-1.c

## Purpose
Covers fortified `strncat` checking paths where GCC has to combine string-length reasoning with destination object-size tracking. File banner: Test whether buffer overflow warnings for __strncat_chk builtin are emitted properly.

## Important APIs/Data Structures
Locally defined functions that encode the testcase: `test`.

## Control Flow
Control flow is organized through helper routines such as `test` that encode the cases GCC must accept, reject, or optimize. Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior.

## Dependencies
Source-level dependencies are `"../gcc.c-torture/execute/builtins/chk.h"`. DejaGnu drives it with option sets such as `-O2 -std=gnu99 -ftrack-macro-expansion=0`. The shared `chk.h` support header supplies fortified wrappers and runtime helpers used across `_chk` overflow tests.

## Integration Points
Its integration point is mostly through the C front end, standard library pattern recognition, or optimizer transformations rather than an explicit `__builtin_*` call. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
This file is sensitive to wording and placement of diagnostics; legitimate compiler refactors can break the test if messages or warning timing shift.

## Test/Build Signals
Harness mode is `compile` with options `-O2 -std=gnu99 -ftrack-macro-expansion=0`. Inline expectations record 4 warnings, 0 errors, 0 final scans, and 0 skip directives. 4 expected warning annotations, 0 expected error annotations, and 0 `dg-final` post-checks are embedded in the source.
