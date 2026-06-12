# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vect-fmaddsubXXXpd.c

## Purpose

This file is a runtime AVX-512F regression test. It runs a small, fixed input scenario under the DejaGNU harness and aborts on any observed mismatch, making it a semantic check for the compiler's AVX-512F lowering path.

## Important APIs/Data Structures

- Locally defined functions: `check_fmaddsub`, `fma_test`.

## Control Flow

Defines 2 top-level functions: `check_fmaddsub`, `fma_test`. Contains 3 loops for lane setup, data traversal, or repeated validation. Conditional checks guard expected results and fall through to `abort`/`__builtin_abort` on mismatch (2 visible branch checks).

## Dependencies

Includes `"fma-check.h"`. Compilation is forced with options `-O3 -mfma -save-temps -mavx512f -mprefer-vector-width=512`. The test only runs when effective-target checks such as `avx512f` pass.

## Integration Points

The file plugs into the GCC DejaGNU testsuite as a `run` test.

## Risks

Runtime coverage is narrow and uses fixed constants, so it is good at catching regressions in lowering or lane order but not exhaustive across edge cases. The test assumes FMA helper code remains compatible with AVX-512F vector widths and with the current compiler's contraction decisions.

## Test/Build Signals

`dg-do run` drives the test mode. `dg-options` requests `-O3 -mfma -save-temps -mavx512f -mprefer-vector-width=512`. `dg-require-effective-target` gates execution on avx512f. Execution success is encoded as the absence of `abort`/`__builtin_abort`.
