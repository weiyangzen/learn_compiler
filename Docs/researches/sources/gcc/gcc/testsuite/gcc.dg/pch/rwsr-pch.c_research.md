# Research: sources/gcc/gcc/testsuite/gcc.dg/pch/rwsr-pch.c

## Purpose
Runtime consumer for a PCH-backed helper function that returns a `long long` and is printed.

## Important APIs/Data Structures
- Key callable symbols: `printf`, `main`.

## Control Flow
The PCH-backed header is consumed first, then the main TU performs a very small amount of code generation or preprocessing. The important flow is whether GCC accepts, invalidates, or reuses the precompiled state under the requested options.

## Dependencies
- Source-level dependencies: `#include "rwsr-pch.h"`.

## Integration Points
- Integration point: GCC precompiled-header creation and reuse logic, especially macro state, option compatibility, and include/import handling.

## Risks
- Many behaviors depend on unlisted companion headers or precompiled artifacts; regressions can come from header state, not just this file body.

## Test/Build Signals
- Harness mode: `compile`.
