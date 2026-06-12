# Research: sources/gcc/gcc/testsuite/gcc.dg/pch/embed-1.c

## Purpose
Checks that a PCH-backed header can coexist with C23 `#embed` data and that the embedded bytes match at runtime.

## Important APIs/Data Structures
- Key callable symbols: `main`.

## Control Flow
The PCH-backed header is consumed first, then the main TU performs a very small amount of code generation or preprocessing. The important flow is whether GCC accepts, invalidates, or reuses the precompiled state under the requested options.

## Dependencies
- Source-level dependencies: `#include "embed-1.h"`.
- Key harness options: `-std=c23 --embed-dir=${srcdir}/c-c++-common/cpp/embed-dir`.

## Integration Points
- Integration point: GCC precompiled-header creation and reuse logic, especially macro state, option compatibility, and include/import handling.

## Risks
- Many behaviors depend on unlisted companion headers or precompiled artifacts; regressions can come from header state, not just this file body.

## Test/Build Signals
- Harness mode: `compile`.
