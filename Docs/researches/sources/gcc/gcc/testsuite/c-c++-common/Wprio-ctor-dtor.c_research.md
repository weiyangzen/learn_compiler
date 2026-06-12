# Research: sources/gcc/gcc/testsuite/c-c++-common/Wprio-ctor-dtor.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wno-prio-ctor-dtor. It uses the Wprio-ctor-dtor scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior.

## Important APIs/data structures
- Declared helper/prototype surface: construct1, construct2, destruct1, destruct2.
- Attribute spellings exercised: constructor (10, constructor (100, constructor (101, destructor (1, destructor (02, destructor (102.

## Control flow
The file has no substantive function body and instead relies on declarations, initializers, or directives to trigger diagnostics. Most coverage is expressed through static initializers, declarations, or single expressions instead of deeper statement flow.

## Dependencies
Declared external or forward APIs: construct1, construct2, destruct1, destruct2.

## Integration points
DejaGnu action: compile. Primary harness options: -Wno-prio-ctor-dtor. The integration contract is the inline `dg-*` expectations in Wprio-ctor-dtor.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
Attribute parsing is central here, so namespace spelling, ignored-attribute policy, or inline attribute semantics can change the expected diagnostics.

## Test/build signals
Build/test signals are entirely declarative: 10 source lines, 1 dg-do markers, 1 dg-options markers.
