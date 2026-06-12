# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vfnmsubXXXss-3.c

## Purpose
This file is a thin wrapper around `avx512f-vfnmsubXXXss-2.c`. Its job is to rerun the same AVX-512 semantic test for negated fused multiply-subtract under the local DejaGNU settings from this wrapper, rather than introducing new logic of its own.

## Important APIs/Data Structures
- The file is intentionally small and relies mostly on the Intel intrinsic API plus the surrounding DejaGNU directives as its interface surface.

## Control Flow
- The preprocessor textually includes `avx512f-vfnmsubXXXss-2.c`, so the imported file provides the executable test body and all reference checks.
- DejaGNU then builds the combined translation unit with `dg-do run` and the local option string, which is the only behavioral change introduced here.
- Pass/fail is still determined by the included file's `abort()`-based checks; this wrapper exists to exercise a second optimization or code-generation path.

## Dependencies
- Direct includes: `"avx512f-vfnmsubXXXss-2.c"`.
- Build options requested by the file: `-O0 -mavx512f`.
- Feature/runtime gates declared in the file: `avx512f`.

## Integration Points
- The source lives under `gcc.target/i386`, so it plugs into GCC's target-specific testsuite and is meant to run under the DejaGNU harness rather than as a standalone program.
- Because this file includes another `.c` test verbatim, it is coupled to that neighbor's symbols, helper usage, and pass/fail logic.

## Risks
- The run-time coverage is only as strong as the reference model in this file. If `CALC`/`compute_*` is wrong in the same way as the intrinsic expansion, the regression can slip through.
- Because this wrapper reuses another C file by inclusion, edits to the included test can silently change what this file validates without modifying the wrapper itself.

## Test/Build Signals
- Test mode: `dg-do run`.
- Compiler options: `-O0 -mavx512f`.
- Prerequisite effective targets: `avx512f`.
- Primary success signal: the translation unit compiles and links under the requested AVX-512 target options.
