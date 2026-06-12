# Research: sources/gcc/gcc/testsuite/gcc.dg/pch/except-1.c

## Purpose
Checks PCH use under exception-enabled compilation.

## Important APIs/Data Structures
- Key callable symbols: `main`.

## Control Flow
The PCH-backed header is consumed first, then the main TU performs a very small amount of code generation or preprocessing. The important flow is whether GCC accepts, invalidates, or reuses the precompiled state under the requested options.

## Dependencies
- Source-level dependencies: `#include "except-1.h"`.
- Key harness options: `-fexceptions -I.`.
- Harness prerequisites: `/* { dg-require-effective-target exceptions } */`.

## Integration Points
- Integration point: GCC precompiled-header creation and reuse logic, especially macro state, option compatibility, and include/import handling.

## Risks
- Coverage is target-dependent, so a change in effective-target logic can hide or surface failures without any source change.
- Many behaviors depend on unlisted companion headers or precompiled artifacts; regressions can come from header state, not just this file body.

## Test/Build Signals
- Harness mode: `compile`.
