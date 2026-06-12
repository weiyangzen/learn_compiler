# Research: sources/gcc/gcc/testsuite/gcc.dg/pch/import-1.c

## Purpose
Checks the mix of `#include`, Objective-C-style `#import`, and `#pragma once` around a PCH-backed header.

## Important APIs/Data Structures
- This file relies on small declarations, directives, and helper symbols rather than a large API surface.

## Control Flow
The PCH-backed header is consumed first, then the main TU performs a very small amount of code generation or preprocessing. The important flow is whether GCC accepts, invalidates, or reuses the precompiled state under the requested options.

## Dependencies
- Source-level dependencies: `#include "import-1.h"`, `#include "import-1a.h"`, `#import "import-1b.h"`, `#include "import-1c.h"`.
- Key harness options: `-I. -I $srcdir/gcc.dg/pch -Wno-deprecated`.

## Integration Points
- Integration point: GCC precompiled-header creation and reuse logic, especially macro state, option compatibility, and include/import handling.

## Risks
- Many behaviors depend on unlisted companion headers or precompiled artifacts; regressions can come from header state, not just this file body.

## Test/Build Signals
- Harness mode: `compile`.
