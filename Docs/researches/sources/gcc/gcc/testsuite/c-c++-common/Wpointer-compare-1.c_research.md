# Research: sources/gcc/gcc/testsuite/c-c++-common/Wpointer-compare-1.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wpointer-compare. It uses the Wpointer-compare-1 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c++/64767.

## Important APIs/data structures
- Function definitions under test: f1, f2, f3.

## Control flow
Top-level executable coverage comes from f1, f2, f3. Control constructs exercised include 3 return.

## Dependencies
The case is mostly self-contained and depends on the testsuite harness plus the front end's built-in parsing and constant-folding rules.

## Integration points
DejaGnu action: compile. Primary harness options: -Wpointer-compare. Additional harness options: -std=c++03" { target c++. Target or language gating appears in c++. The integration contract is the inline `dg-*` expectations in Wpointer-compare-1.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The case spans both C and C++ parsing modes, which raises the chance of language-version-specific drift.

## Test/build signals
Build/test signals are entirely declarative: 65 source lines, 1 dg-do markers, 1 dg-options markers, 1 dg-additional-options markers, 20 dg-warning markers.
