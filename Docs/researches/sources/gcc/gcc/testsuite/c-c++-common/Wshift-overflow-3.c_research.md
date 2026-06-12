# Research: sources/gcc/gcc/testsuite/c-c++-common/Wshift-overflow-3.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wshift-overflow. It uses the Wshift-overflow-3 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c++/55095.

## Important APIs/data structures
- Function definitions under test: fn.
- Preprocessor fixtures: INTM1, INTM2, LLONGM1, LLONGM2, INT_MIN, LONG_LONG_MIN.

## Control flow
Top-level executable coverage comes from fn. Most coverage is expressed through static initializers, declarations, or single expressions instead of deeper statement flow.

## Dependencies
The case is mostly self-contained and depends on the testsuite harness plus the front end's built-in parsing and constant-folding rules.

## Integration points
DejaGnu action: compile { target int32. Primary harness options: -O -Wshift-overflow. Additional harness options: -std=gnu90" { target c, -std=c++03" { target c++. Target or language gating appears in int32, c, c++. The integration contract is the inline `dg-*` expectations in Wshift-overflow-3.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The case spans both C and C++ parsing modes, which raises the chance of language-version-specific drift.

## Test/build signals
Build/test signals are entirely declarative: 64 source lines, 1 dg-do markers, 1 dg-options markers, 2 dg-additional-options markers, 22 dg-warning markers.
