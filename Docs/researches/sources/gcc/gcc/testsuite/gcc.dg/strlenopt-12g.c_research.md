# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-12g.c

## Purpose
Linux/GNU-only wrapper that reruns the `strlenopt-12.c` runtime checks in an environment expected to provide `stpcpy`. These tests exercise the strlen optimization pass and its ability to replace string routines with memcpy-like operations while preserving lengths.

## Important APIs/Data Structures
Headers used directly in the file: `strlenopt-12.c`. Key macros or compile-time helpers: `USE_GNU`.

## Control Flow
Execution path: the harness compiles and runs the file, and success is determined by returning normally while any mismatch calls `abort`/`__builtin_abort` or intentionally triggers a protected failure path.

## Dependencies
Source-level dependencies are limited to `strlenopt-12.c`. The compiler-option contract is explicit in the file, e.g. /* { dg-options "-O2" } */

## Integration Points
Primary integration point: the `strlen` pass, plus builtin folding of `strcpy`, `strcat`, `strchr`, `memcpy`, and sometimes `stpcpy`.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct. Portability risk is explicit because many expectations depend on target features, endianness, pointer size, alignment rules, or backend-specific frame layout.

## Test/Build Signals
Key directives: /* { dg-do run { target *-*-linux* *-*-gnu* *-*-uclinux* } } */ /* { dg-options "-O2" } */
