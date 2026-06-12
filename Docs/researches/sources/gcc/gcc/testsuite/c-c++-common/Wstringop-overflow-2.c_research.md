# Research: sources/gcc/gcc/testsuite/c-c++-common/Wstringop-overflow-2.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wall, -Wno-array-bounds. It uses the Wstringop-overflow-2 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR middle-end/91458 - inconsistent warning for writing past the end.

## Important APIs/data structures
- Function definitions under test: gax_, gax0, gax0_, gax1, gax2, gaxp, and 18 more.
- Declared helper/prototype surface: sink.
- Struct data carriers: Ax, A0, A1, A1i.

## Control flow
Top-level executable coverage comes from gax_, gax0, gax0_, gax1, gax2, gaxp, and 18 more. Control constructs exercised include 25 for. There are 1 switch labels, which is relevant for fallthrough-oriented matching.

## Dependencies
Declared external or forward APIs: sink.

## Integration points
DejaGnu action: compile. Primary harness options: -O2 -Wall -Wno-array-bounds -fno-ipa-icf. Target or language gating appears in { vect_slp_v2qi_store_unalign, { vect_slp_v4qi_store_align. The integration contract is the inline `dg-*` expectations in Wstringop-overflow-2.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
Some expectations are marked `xfail`, so behavior is known to vary across targets or optimization pipelines. Optimization is part of the stimulus, so early folding or inlining changes can shift whether the warning fires.

## Test/build signals
Build/test signals are entirely declarative: 348 source lines, 1 dg-do markers, 1 dg-options markers, 72 dg-warning markers, 4 dg-message markers.
