# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-early-break_130.c

## Purpose
This GCC vector testsuite file exercises early-break vectorization in `tree-vect`. The source comment frames it as: This was reduced from gcc/fortran/scanner.cc:gfc_widechar_to_char. The problem was that we omitted adding the vector skip guard when versioning for aliasing. When invoked on a string that is 28 bytes long, that caused us to enter the vector body after having peeled 15 iterations, leaving only 13 iterations to be performed as vector, but the vector body performs 16 (thus overflowing the res buffer by three bytes)..

## Important APIs/data structures
Defined functions: main. Builtin hooks used by the test include __builtin_abort. Attributes affecting code generation include noipa.

## Control flow
Execution centers on main. The file contains 3 `for` loops; representative headers are i = 0; i < length; i++, n = 0; str[n]; n++, int i = 0; i < n; i++. There are 7 explicit conditional branches, which is relevant to if-conversion and masked-operation coverage. Scalar validation loops are fenced with `#pragma GCC novector` so correctness checks do not interfere with the loop being measured.

## Dependencies
Direct includes: <sys/mman.h>, <unistd.h>, <stdio.h>, <stdint.h>, <string.h>. Target prerequisites: mmap, sysconf. Compilation depends on test harness options such as vect_early_break.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for early-break vectorization. Non-trivial helper call sites include __builtin_abort, sysconf, fprintf, mmap, mprotect, memset.

## Risks
Alignment assumptions are central; regressions could silently change whether GCC peels, versions, or vectorizes the loop. Pointer alias reasoning matters here, so conservative dependence analysis can change the expected optimization outcome. Pattern-recognition coverage depends on middle-end canonicalization; small GIMPLE changes can invalidate dump-based expectations.

## Test/build signals
Primary harness mode is `run`. The file includes scalar-only verification loops to keep correctness checks separate from optimization evidence.
