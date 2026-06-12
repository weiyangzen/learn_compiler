# Research: sources/gcc/gcc/testsuite/c-c++-common/Wmemset-transposed-args1.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wall. It uses the Wmemset-transposed-args1 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior.

## Important APIs/data structures
- Function definitions under test: foo.
- Declared helper/prototype surface: memset.

## Control flow
Top-level executable coverage comes from foo. Most coverage is expressed through static initializers, declarations, or single expressions instead of deeper statement flow.

## Dependencies
Declared external or forward APIs: memset. Library-facing calls under test: memset.

## Integration points
DejaGnu action: compile. Primary harness options: -Wall. The integration contract is the inline `dg-*` expectations in Wmemset-transposed-args1.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The case spans both C and C++ parsing modes, which raises the chance of language-version-specific drift.

## Test/build signals
Build/test signals are entirely declarative: 31 source lines, 1 dg-do markers, 1 dg-options markers, 9 dg-warning markers.
