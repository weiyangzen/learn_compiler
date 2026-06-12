# Research: sources/gcc/gcc/testsuite/gcc.dg/pch/decl-4.c

## Purpose
Consumes nested struct/member declarations from a PCH-backed header and dereferences them in expressions.

## Important APIs/Data Structures
- Key callable symbols: `bar`.

## Control Flow
The PCH-backed header is consumed first, then the main TU performs a very small amount of code generation or preprocessing. The important flow is whether GCC accepts, invalidates, or reuses the precompiled state under the requested options.

## Dependencies
- Source-level dependencies: `#include "decl-4.h"`.

## Integration Points
- Integration point: GCC precompiled-header creation and reuse logic, especially macro state, option compatibility, and include/import handling.

## Risks
- Many behaviors depend on unlisted companion headers or precompiled artifacts; regressions can come from header state, not just this file body.

## Test/Build Signals
- Harness mode: `compile`.
