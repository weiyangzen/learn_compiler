# Research: sources/gcc/gcc/testsuite/gcc.dg/pch/warn-1.c

## Purpose
Checks that redefining a macro in the main TU invalidates a candidate PCH and emits the expected reason.

## Important APIs/Data Structures
- Key callable symbols: `main`.
- Relevant macros/directives: `DEFINED_VALUE`.

## Control Flow
The PCH-backed header is consumed first, then the main TU performs a very small amount of code generation or preprocessing. The important flow is whether GCC accepts, invalidates, or reuses the precompiled state under the requested options.

## Dependencies
- Source-level dependencies: `#include "warn-1.h"/* { dg-warning "not used because .DEFINED_VALUE. is defined" } */`.
- Key harness options: `-I. -Winvalid-pch`.

## Integration Points
- Integration point: GCC precompiled-header creation and reuse logic, especially macro state, option compatibility, and include/import handling.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.
- Many behaviors depend on unlisted companion headers or precompiled artifacts; regressions can come from header state, not just this file body.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 1 warnings, 2 errors, 1 note/message checks.
