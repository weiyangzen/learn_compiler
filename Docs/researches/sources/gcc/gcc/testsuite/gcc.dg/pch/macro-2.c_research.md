# Research: sources/gcc/gcc/testsuite/gcc.dg/pch/macro-2.c

## Purpose
Checks interaction between TU-local macro definitions and macros originating from a PCH.

## Important APIs/Data Structures
- Key callable symbols: `main`.
- Relevant macros/directives: `DEFINED_VALUE_2`.

## Control Flow
The PCH-backed header is consumed first, then the main TU performs a very small amount of code generation or preprocessing. The important flow is whether GCC accepts, invalidates, or reuses the precompiled state under the requested options.

## Dependencies
- Source-level dependencies: `#include "macro-2.h"`.

## Integration Points
- Integration point: GCC precompiled-header creation and reuse logic, especially macro state, option compatibility, and include/import handling.

## Risks
- Many behaviors depend on unlisted companion headers or precompiled artifacts; regressions can come from header state, not just this file body.

## Test/Build Signals
- Harness mode: `compile`.
