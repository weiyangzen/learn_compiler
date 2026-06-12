# Research: sources/gcc/gcc/testsuite/c-c++-common/Wshift-negative-value-5.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wshift-negative-value. It uses the Wshift-negative-value-5 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c/65179.

## Important APIs/data structures
- Function definitions under test: left, right.
- Enum state carriers: E.

## Control flow
Top-level executable coverage comes from left, right. Control constructs exercised include 2 for, 2 return.

## Dependencies
The case is mostly self-contained and depends on the testsuite harness plus the front end's built-in parsing and constant-folding rules.

## Integration points
DejaGnu action: compile. Primary harness options: -O -Wshift-negative-value. Additional harness options: -std=c++03" { target c++, -std=c90" { target c. Target or language gating appears in c++, c. The integration contract is the inline `dg-*` expectations in Wshift-negative-value-5.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The case spans both C and C++ parsing modes, which raises the chance of language-version-specific drift.

## Test/build signals
Build/test signals are entirely declarative: 50 source lines, 1 dg-do markers, 1 dg-options markers, 2 dg-additional-options markers, 3 dg-warning markers.
