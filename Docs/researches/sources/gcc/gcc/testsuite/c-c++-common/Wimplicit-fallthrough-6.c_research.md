# Research: sources/gcc/gcc/testsuite/c-c++-common/Wimplicit-fallthrough-6.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wimplicit-fallthrough. It uses the Wimplicit-fallthrough-6 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c/7652.

## Important APIs/data structures
- Function definitions under test: f.
- Declared helper/prototype surface: bar, __attribute__.
- Attribute spellings exercised: fallthrough.

## Control flow
Top-level executable coverage comes from f. Control constructs exercised include 22 switch, 11 if, 1 while, 1 goto, 11 return. There are 42 switch labels, which is relevant for fallthrough-oriented matching.

## Dependencies
Declared external or forward APIs: bar, __attribute__.

## Integration points
DejaGnu action: compile. Primary harness options: -Wimplicit-fallthrough. Target or language gating appears in c, c++. The integration contract is the inline `dg-*` expectations in Wimplicit-fallthrough-6.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The case spans both C and C++ parsing modes, which raises the chance of language-version-specific drift. Attribute parsing is central here, so namespace spelling, ignored-attribute policy, or inline attribute semantics can change the expected diagnostics.

## Test/build signals
Build/test signals are entirely declarative: 305 source lines, 1 dg-do markers, 1 dg-options markers, 12 dg-warning markers.
