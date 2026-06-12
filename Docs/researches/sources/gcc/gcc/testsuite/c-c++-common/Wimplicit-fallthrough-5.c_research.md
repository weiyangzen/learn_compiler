# Research: sources/gcc/gcc/testsuite/c-c++-common/Wimplicit-fallthrough-5.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wimplicit-fallthrough. It uses the Wimplicit-fallthrough-5 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c/7652.

## Important APIs/data structures
- Function definitions under test: f.
- Declared helper/prototype surface: bar, die, __attribute__.
- Attribute spellings exercised: noreturn, fallthrough.

## Control flow
Top-level executable coverage comes from f. Control constructs exercised include 10 switch, 2 goto, 2 return. There are 20 switch labels, which is relevant for fallthrough-oriented matching.

## Dependencies
Declared external or forward APIs: bar, die, __attribute__.

## Integration points
DejaGnu action: compile. Primary harness options: -Wimplicit-fallthrough. The integration contract is the inline `dg-*` expectations in Wimplicit-fallthrough-5.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
Attribute parsing is central here, so namespace spelling, ignored-attribute policy, or inline attribute semantics can change the expected diagnostics.

## Test/build signals
Build/test signals are entirely declarative: 109 source lines, 1 dg-do markers, 1 dg-options markers.
