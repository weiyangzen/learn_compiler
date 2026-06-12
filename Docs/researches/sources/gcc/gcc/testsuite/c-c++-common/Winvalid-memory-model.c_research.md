# Research: sources/gcc/gcc/testsuite/c-c++-common/Winvalid-memory-model.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for Winvalid-memory-model. It uses the Winvalid-memory-model scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR middle-end/99612 - Missing warning on incorrect memory order without.

## Important APIs/data structures
- Function definitions under test: __attribute__, test_load, test_store, test_exchange, test_compare_exchange, test_add_fetch, and 1 more.
- Declared helper/prototype surface: __atomic_store_n, __atomic_exchange_n, __atomic_compare_exchange_n, cmpxchg, __atomic_add_fetch, __atomic_sub_fetch.
- Preprocessor fixtures: bool, cmpxchg.
- Attribute spellings exercised: always_inline.

## Control flow
Top-level executable coverage comes from __attribute__, test_load, test_store, test_exchange, test_compare_exchange, test_add_fetch, and 1 more. Control constructs exercised include 4 if, 5 for, 1 return.

## Dependencies
Declared external or forward APIs: __atomic_store_n, __atomic_exchange_n, __atomic_compare_exchange_n, cmpxchg, __atomic_add_fetch, __atomic_sub_fetch.

## Integration points
DejaGnu action: compile. Primary harness options: -O0 -ftrack-macro-expansion=0. Target or language gating appears in *-*-*. The integration contract is the inline `dg-*` expectations in Winvalid-memory-model.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
Optimization is part of the stimulus, so early folding or inlining changes can shift whether the warning fires. The case spans both C and C++ parsing modes, which raises the chance of language-version-specific drift. Attribute parsing is central here, so namespace spelling, ignored-attribute policy, or inline attribute semantics can change the expected diagnostics.

## Test/build signals
Build/test signals are entirely declarative: 239 source lines, 1 dg-do markers, 1 dg-options markers, 29 dg-warning markers, 2 dg-message markers.
