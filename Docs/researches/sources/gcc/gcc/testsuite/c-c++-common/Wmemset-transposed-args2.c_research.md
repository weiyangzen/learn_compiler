# Research: sources/gcc/gcc/testsuite/c-c++-common/Wmemset-transposed-args2.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wall. It uses the Wmemset-transposed-args2 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior.

## Important APIs/data structures
- Function definitions under test: foo.
- Declared helper/prototype surface: memset.

## Control flow
Top-level executable coverage comes from foo. Most coverage is expressed through static initializers, declarations, or single expressions instead of deeper statement flow.

## Dependencies
Declared external or forward APIs: memset. Library-facing calls under test: memset.

## Integration points
DejaGnu action: compile { target { c || c++11. Primary harness options: -Wall. Additional harness options: -std=gnu99" { target c. Target or language gating appears in { c || c++11, c. The integration contract is the inline `dg-*` expectations in Wmemset-transposed-args2.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The case spans both C and C++ parsing modes, which raises the chance of language-version-specific drift.

## Test/build signals
Build/test signals are entirely declarative: 20 source lines, 1 dg-do markers, 1 dg-options markers, 1 dg-additional-options markers, 2 dg-warning markers.
