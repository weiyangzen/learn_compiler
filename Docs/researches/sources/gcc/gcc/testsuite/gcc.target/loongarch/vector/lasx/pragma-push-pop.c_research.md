# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/pragma-push-pop.c

## Purpose
This file tests that `#pragma GCC push_options` and `#pragma GCC target ("no-lasx")` correctly disable LASX for a scoped function and restore it afterward. It protects per-function target option handling.

## Important APIs/Data Structures
- Uses external vector globals `v8i32 a, b, c` from `<lasxintrin.h>`.
- `test` performs `a = b + c;` inside a `no-lasx` target region.
- `test1` uses `__builtin_lasx_xvsll_w (a, b)` after `#pragma GCC pop_options`.

## Control Flow
- `test` is compiled with LASX disabled due to the pushed target options.
- `test1` is compiled after options are popped and should therefore use LASX again.
- There is no runtime path; this is purely code-generation scope validation.

## Dependencies
- `<lasxintrin.h>` for `v8i32` and the LASX builtin.
- Compiler support for target pragmas.
- Assembly checks in `dg-final`.

## Integration Points
- Verifies interaction between front-end pragmas and backend instruction selection.
- Guards against state leakage where LASX remains enabled or disabled across function boundaries.

## Risks
- The non-LASX `a = b + c` expression may still compile in some fallback vector form, so the exact assembly checks are essential.
- The test is tightly coupled to current instruction naming and optimization behavior.

## Test/Build Signals
- `scan-assembler-not "xvadd\\.w"` ensures `test` does not use a LASX add instruction.
- `scan-assembler "xvsll\\.w"` ensures `test1` still sees LASX after the pop.
- Built with `-O2 -mlasx`.
