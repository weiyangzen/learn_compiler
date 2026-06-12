# Research: sources/gcc/gcc/testsuite/gcc.dg/pch/counter-2.c

## Purpose
Forces a PCH invalidation because `__COUNTER__` state differs, then checks the invalid-PCH diagnostics.

## Important APIs/Data Structures
- Key callable symbols: `main`.

## Control Flow
The PCH-backed header is consumed first, then the main TU performs a very small amount of code generation or preprocessing. The important flow is whether GCC accepts, invalidates, or reuses the precompiled state under the requested options.

## Dependencies
- Source-level dependencies: `#include "counter-2.h" /* { dg-warning "not used because '__COUNTER__' is invalid" } */`.
- Key harness options: `-I. -Winvalid-pch`.

## Integration Points
- Integration point: GCC precompiled-header creation and reuse logic, especially macro state, option compatibility, and include/import handling.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.
- Many behaviors depend on unlisted companion headers or precompiled artifacts; regressions can come from header state, not just this file body.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 1 warnings, 2 errors, 1 note/message checks.
