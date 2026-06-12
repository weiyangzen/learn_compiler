# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/ctf/ctf-skip-types-6.c

## Purpose
This file is a GCC testsuite case for CTF debug-info emission. It uses a minimized declaration or code-generation scenario to keep the stimulus small while forcing the compiler to exercise the `ctf-skip-types-6.c` scenario.

## Important APIs/Data Structures
- Top-level objects or constants: _Decimal32 d32; _Decimal64 d64; _Decimal128 d128
- Attributes/keywords under test: _Decimal32, _Decimal64, _Decimal128

## Control Flow
There is no meaningful runtime path. The file relies on declarations, definitions, or initializers at file scope so the compiler must encode the targeted language construct in diagnostics or debug info.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Targets the CTF back end by compiling with `-gctf`, often plus `-dA` so assembler sections can be scanned.

## Risks
- Because the source is minimal, it may miss adjacent cases; it validates one narrow regression or encoding path rather than broad language coverage.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "-gctf" } */
- /* { dg-require-effective-target dfp } */
