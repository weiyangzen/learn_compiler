# Research: sources/gcc/gcc/testsuite/c-c++-common/Wint-to-pointer-cast-3.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wno-int-to-pointer-cast. It uses the Wint-to-pointer-cast-3 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior.

## Important APIs/data structures
- Function definitions under test: f, g.

## Control flow
Top-level executable coverage comes from f, g. Control constructs exercised include 2 return.

## Dependencies
The case is mostly self-contained and depends on the testsuite harness plus the front end's built-in parsing and constant-folding rules.

## Integration points
DejaGnu action: compile. Primary harness options: -Wno-int-to-pointer-cast. Target or language gating appears in c, c++. The integration contract is the inline `dg-*` expectations in Wint-to-pointer-cast-3.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The case spans both C and C++ parsing modes, which raises the chance of language-version-specific drift.

## Test/build signals
Build/test signals are entirely declarative: 22 source lines, 1 dg-do markers, 1 dg-options markers, 1 dg-warning markers, 1 dg-error markers.
