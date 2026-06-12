# Research: sources/gcc/gcc/testsuite/gcc.dg/dll-10.c

## Purpose
This file is a GCC `gcc.dg` regression test for Windows DLL import/export code generation.

## Important APIs/Data Structures
- Function `i1()` is a direct compilation or runtime probe.
- Function `e2()` is a direct compilation or runtime probe.
- Function `i3()` is a direct compilation or runtime probe.
- Function `e3()` is a direct compilation or runtime probe.
- Function `i4()` is a direct compilation or runtime probe.
- Function `e4()` is a direct compilation or runtime probe.

## Control Flow
The file defines focused helper routines that are compiled or analyzed directly by the DejaGnu harness.

## Dependencies
- Depends primarily on the DejaGnu `gcc.dg` harness and the compiler front end handling this translation unit.

## Integration Points
- Integrated through the `gcc.dg` DejaGnu harness, which interprets embedded `dg-*` comments as the test contract.

## Risks
- The file is small and targeted, but its narrow shape means small front-end or optimizer changes can flip the observed result.

## Test/Build Signals
- Harness directives present: `dg-do`, `dg-require-dll`, `dg-additional-sources`, `dg-options`, `dg-prune-output`, `dg-xfail-if`.
- Key option lines: `/* { dg-options "-w -O2 -std=gnu99 -fno-keep-inline-dllexport" } */`.
