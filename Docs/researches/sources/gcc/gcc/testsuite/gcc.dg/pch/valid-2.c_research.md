# Research: sources/gcc/gcc/testsuite/gcc.dg/pch/valid-2.c

## Purpose
Checks that exception-setting mismatches invalidate a PCH.

## Important APIs/Data Structures
- This file relies on small declarations, directives, and helper symbols rather than a large API surface.

## Control Flow
The PCH-backed header is consumed first, then the main TU performs a very small amount of code generation or preprocessing. The important flow is whether GCC accepts, invalidates, or reuses the precompiled state under the requested options.

## Dependencies
- Source-level dependencies: `#include "valid-2.h" /* { dg-warning "settings for -fexceptions do not match" } */`.
- Key harness options: `-I. -Winvalid-pch -fexceptions`.
- Harness prerequisites: `/* { dg-require-effective-target exceptions } */`.

## Integration Points
- Integration point: GCC precompiled-header creation and reuse logic, especially macro state, option compatibility, and include/import handling.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.
- Coverage is target-dependent, so a change in effective-target logic can hide or surface failures without any source change.
- Many behaviors depend on unlisted companion headers or precompiled artifacts; regressions can come from header state, not just this file body.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 1 warnings, 2 errors, 1 note/message checks.
