# Research: sources/gcc/gcc/testsuite/c-c++-common/Wstrict-flex-arrays.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wstrict-flex-arrays. It uses the Wstrict-flex-arrays scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior.

## Important APIs/data structures
- Function definitions under test: main.

## Control flow
Top-level executable coverage comes from main. Control constructs exercised include 1 return.

## Dependencies
The case is mostly self-contained and depends on the testsuite harness plus the front end's built-in parsing and constant-folding rules.

## Integration points
DejaGnu action: compile. Primary harness options: -O2 -Wstrict-flex-arrays. Target or language gating appears in *-*-*. The integration contract is the inline `dg-*` expectations in Wstrict-flex-arrays.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
Optimization is part of the stimulus, so early folding or inlining changes can shift whether the warning fires.

## Test/build signals
Build/test signals are entirely declarative: 9 source lines, 1 dg-do markers, 1 dg-options markers, 1 dg-warning markers.
