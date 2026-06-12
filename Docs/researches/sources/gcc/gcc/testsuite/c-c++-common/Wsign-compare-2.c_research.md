# Research: sources/gcc/gcc/testsuite/c-c++-common/Wsign-compare-2.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wsign-compare. It uses the Wsign-compare-2 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior.

## Important APIs/data structures
- Function definitions under test: f1, f2, f3, f4, f5, f6, and 12 more.

## Control flow
Top-level executable coverage comes from f1, f2, f3, f4, f5, f6, and 12 more. Control constructs exercised include 18 return.

## Dependencies
The case is mostly self-contained and depends on the testsuite harness plus the front end's built-in parsing and constant-folding rules.

## Integration points
DejaGnu action: compile { target { ilp32 || lp64. Primary harness options: -Wsign-compare. Target or language gating appears in { ilp32 || lp64, c. The integration contract is the inline `dg-*` expectations in Wsign-compare-2.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The main risk is diagnostic churn: small parser or warning-heuristic changes can alter message wording or source location matching.

## Test/build signals
Build/test signals are entirely declarative: 112 source lines, 1 dg-do markers, 1 dg-options markers, 8 dg-warning markers, 10 dg-bogus markers.
