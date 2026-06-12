# Research: sources/gcc/gcc/testsuite/gcc.dg/pch/decl-3.c

## Purpose
Consumes typedefs and opaque pointer types from a PCH-backed header and uses them in returned values.

## Important APIs/Data Structures
- Types/classes: `foo`.
- Key callable symbols: `bar`.

## Control Flow
The PCH-backed header is consumed first, then the main TU performs a very small amount of code generation or preprocessing. The important flow is whether GCC accepts, invalidates, or reuses the precompiled state under the requested options.

## Dependencies
- Source-level dependencies: `#include "decl-3.h"`.

## Integration Points
- Integration point: GCC precompiled-header creation and reuse logic, especially macro state, option compatibility, and include/import handling.

## Risks
- Many behaviors depend on unlisted companion headers or precompiled artifacts; regressions can come from header state, not just this file body.

## Test/Build Signals
- Harness mode: `compile`.
