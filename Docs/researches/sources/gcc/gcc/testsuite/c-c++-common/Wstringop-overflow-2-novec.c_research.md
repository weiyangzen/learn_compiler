# Research: sources/gcc/gcc/testsuite/c-c++-common/Wstringop-overflow-2-novec.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wall, -Wno-array-bounds. It uses the Wstringop-overflow-2-novec scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR middle-end/91458 - inconsistent warning for writing past the end.

## Important APIs/data structures
- Function definitions under test: ga1__, ga1_0_, ga1_1, ga1i__, ga1i_0_, ga1i_1.
- Declared helper/prototype surface: sink.
- Struct data carriers: A1, A1i.

## Control flow
Top-level executable coverage comes from ga1__, ga1_0_, ga1_1, ga1i__, ga1i_0_, ga1i_1. Control constructs exercised include 7 for.

## Dependencies
Declared external or forward APIs: sink.

## Integration points
DejaGnu action: compile. Primary harness options: -O2 -fno-tree-vectorize -Wall -Wno-array-bounds -fno-ipa-icf. The integration contract is the inline `dg-*` expectations in Wstringop-overflow-2-novec.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
Optimization is part of the stimulus, so early folding or inlining changes can shift whether the warning fires.

## Test/build signals
Build/test signals are entirely declarative: 126 source lines, 1 dg-do markers, 1 dg-options markers, 24 dg-warning markers, 2 dg-message markers.
