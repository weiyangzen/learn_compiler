# Research: sources/gcc/gcc/testsuite/gcc.target/microblaze/others/mem_reload.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MicroBlaze backend, exercising a minimal backend-specific source shape whose behavior is defined by its directives and emitted code.

## Important APIs/Data Structures
Macros: `ROTR`, `Sigma0`, `Sigma1`, `Ch`, `Maj`, `ROUND_00_15`, `ROUND_16_80`. Defined functions: `testfunc1`, `testfunc2`.

## Control Flow
A `for` loop appears, making loop-branch emission part of the test surface. A `while` loop appears, which adds explicit loop-control lowering to the exercised code. Control is split across a small helper set: `testfunc1`, `testfunc2`.

## Dependencies
Harness dependencies: the exact `dg-options` backend configuration.

## Integration Points
The file integrates with the MicroBlaze backend by selecting ISA/addressing modes and validating emitted instructions or sections.

## Risks
The dominant risk is backend-output drift: these tests are intentionally tiny, so equivalent code-generation changes can require expectation updates.

## Test/Build Signals
Option surface: `dg-options "-O2 -fPIC"`.
