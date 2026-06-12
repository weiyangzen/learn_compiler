# Research: sources/gcc/gcc/testsuite/gcc.dg/pch/cpp-3.c

## Purpose
Uses `-H` include tracing to check the include graph when a PCH-backed header pulls in nested headers.

## Important APIs/Data Structures
- Key callable symbols: `main`.

## Control Flow
The PCH-backed header is consumed first, then the main TU performs a very small amount of code generation or preprocessing. The important flow is whether GCC accepts, invalidates, or reuses the precompiled state under the requested options.

## Dependencies
- Source-level dependencies: `#include "cpp-3.h"`, `#include "cpp-3a.h"`.
- Key harness options: `-H -I.`.

## Integration Points
- Integration point: GCC precompiled-header creation and reuse logic, especially macro state, option compatibility, and include/import handling.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.
- Many behaviors depend on unlisted companion headers or precompiled artifacts; regressions can come from header state, not just this file body.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 1 note/message checks.
