# Research: sources/gcc/gcc/testsuite/gcc.dg/pch/import-2.c

## Purpose
Checks that nested `#import` use through an include directory does not duplicate declarations when a PCH is involved.

## Important APIs/Data Structures
- Key callable symbols: `main`.

## Control Flow
The PCH-backed header is consumed first, then the main TU performs a very small amount of code generation or preprocessing. The important flow is whether GCC accepts, invalidates, or reuses the precompiled state under the requested options.

## Dependencies
- Source-level dependencies: `#include "import-2.h"`, `#import "import-2b.h"`.
- Key harness options: `-I. -I $srcdir/gcc.dg/pch/include -Wno-deprecated`.

## Integration Points
- Integration point: GCC precompiled-header creation and reuse logic, especially macro state, option compatibility, and include/import handling.

## Risks
- Many behaviors depend on unlisted companion headers or precompiled artifacts; regressions can come from header state, not just this file body.

## Test/Build Signals
- Harness mode: `compile`.
