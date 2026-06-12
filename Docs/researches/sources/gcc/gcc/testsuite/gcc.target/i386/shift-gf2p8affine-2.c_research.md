# Research: sources/gcc/gcc/testsuite/gcc.target/i386/shift-gf2p8affine-2.c

## Purpose
This is the main semantic test body for the GFNI shift/rotate family. It verifies that vectorized byte shifts and rotates preserve scalar behavior for several positive and negative constant counts.

## Important APIs/Data Structures
The `FUNC(N)` macro generates vectorizable implementations and `novector` reference versions for seven operations per shift amount. `TEST(N, func)` compares two arrays with `memcmp`. Constants `N1` through `N5` cover multiple shift counts, including `-3`, and `FILLER` seeds the arrays.

## Control Flow
`do_test` allocates two 256-byte arrays, fills them with the same byte pattern, runs an optimized function and its `novector` reference twin, then aborts on any mismatch. This repeats for six operation families across five shift counts. `main` only executes the body when `__builtin_cpu_supports("gfni")` is true.

## Dependencies
It uses `<string.h>` for `memset` and `memcmp`, compiler pragmas for vectorization control, and the host CPU feature check builtin.

## Integration Points
This file is both a direct runtime test and a shared include body for `shift-gf2p8affine-5.c`, `-6.c`, and `-7.c`, which change only compilation options and assembler expectations.

## Risks
Negative shift counts are intentionally undefined-looking source patterns and rely on the chosen compiler behavior plus `-Wno-shift-count-negative`. Because wrappers include this file directly, edits here affect multiple tests at once.

## Test/Build Signals
Runtime success is no abort on a GFNI-capable host. Build signals include `dg-require-effective-target` checks for GFNI and AVX-512 feature support.
