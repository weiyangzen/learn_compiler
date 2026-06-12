# Research: sources/gcc/gcc/testsuite/c-c++-common/Wpadded.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wpadded. It uses the Wpadded scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior.

## Important APIs/data structures
- Struct data carriers: S.
- Attribute spellings exercised: aligned(4.

## Control flow
The file has no substantive function body and instead relies on declarations, initializers, or directives to trigger diagnostics. Control constructs exercised include 1 for, 1 while.

## Dependencies
The case is mostly self-contained and depends on the testsuite harness plus the front end's built-in parsing and constant-folding rules.

## Integration points
DejaGnu action: compile. Primary harness options: -Wpadded. The integration contract is the inline `dg-*` expectations in Wpadded.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
Attribute parsing is central here, so namespace spelling, ignored-attribute policy, or inline attribute semantics can change the expected diagnostics.

## Test/build signals
Build/test signals are entirely declarative: 14 source lines, 1 dg-do markers, 1 dg-options markers, 1 dg-warning markers.
