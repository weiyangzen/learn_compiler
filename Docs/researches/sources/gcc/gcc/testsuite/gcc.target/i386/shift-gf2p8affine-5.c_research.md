# Research: sources/gcc/gcc/testsuite/gcc.target/i386/shift-gf2p8affine-5.c

## Purpose
This file is a compile-only wrapper around `shift-gf2p8affine-2.c`. Its role is to reuse the broad runtime-style source body while asserting a different compile-time instruction-selection outcome under `-mavx`.

## Important APIs/Data Structures
There is no new logic here beyond the direct inclusion of `shift-gf2p8affine-2.c`. The effective APIs and data structures are all inherited from that shared source body.

## Control Flow
Compilation preprocesses the included file as if its contents lived here. GCC then optimizes all generated shift and rotate loops under `-mgfni -mavx -O3`. The `dg-final` directive expects 31 `vgf2p8affineqb` instructions in the emitted assembly.

## Dependencies
This wrapper depends entirely on `shift-gf2p8affine-2.c` for executable content and on the x86 backend for AVX+GFNI lowering.

## Integration Points
Its only integration work is parameterization: it changes the target feature set and converts the shared test body into an assembler-count regression check.

## Risks
Include-based reuse means the local intent is easy to miss. The hard-coded count of 31 is sensitive to vectorizer decisions and may need maintenance if loop versioning or epilogue generation changes.

## Test/Build Signals
Success is compile-only: build with the specified options and match exactly 31 `vgf2p8affineqb` instructions.
