# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/simd_correctness_check.h

## Purpose
This header provides the assertion helpers used by many LoongArch SIMD runtime tests. Its job is to compare vector results lane-by-lane and abort with readable diagnostics when a mismatch is found.

## Important APIs/Data Structures
The important APIs are the macros `ASSERTEQ_64`, `ASSERTEQ_32`, and `ASSERTEQ_int`. `ASSERTEQ_64` and `ASSERTEQ_32` iterate over vector elements by reinterpreting each indexed slot as `long long` or `int`, while printing expected and actual hex values through `printf` before calling `abort`.

## Control Flow
Each macro expands to a `do { ... } while (0)` block. The 64-bit and 32-bit variants loop over lanes, track whether any mismatch occurred, and abort after printing all observed failures in that comparison pass.

## Dependencies
The header includes `<stdio.h>`, `<stdlib.h>`, and `<string.h>`. It also assumes the caller's vector objects support `sizeof(res) / sizeof(res[0])` style lane counting and index-based element access.

## Integration Points
This header is the common runtime harness for the large LSX intrinsic correctness tests. Any file that includes it inherits a uniform diagnostic format and a simple pass/fail contract based on process termination.

## Risks
The macros rely on representation assumptions and on pointer punning that would be questionable under strict aliasing, which is why many including tests use `-fno-strict-aliasing`. `ASSERTEQ_int` prints mismatches but does not abort, so callers relying on hard failure there would be disappointed.

## Test/Build Signals
The header itself is not a standalone test. Its signal is indirect: including tests pass when these macros find no mismatch, and fail by printing a detailed line-tagged message and aborting.
