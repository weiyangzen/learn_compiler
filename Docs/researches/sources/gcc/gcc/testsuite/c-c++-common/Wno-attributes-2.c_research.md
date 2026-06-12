# Research: sources/gcc/gcc/testsuite/c-c++-common/Wno-attributes-2.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for Wno-attributes-2. It uses the Wno-attributes-2 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c++/101940.

## Important APIs/data structures
- Attribute spellings exercised: company::attr, company::attr2, yoyodyne::attr, yoyodyne::__attr__, yoyodyne::attrx, yoyodyne::__attrx__, and 27 more.

## Control flow
The file has no substantive function body and instead relies on declarations, initializers, or directives to trigger diagnostics. Most coverage is expressed through static initializers, declarations, or single expressions instead of deeper statement flow.

## Dependencies
The case is mostly self-contained and depends on the testsuite harness plus the front end's built-in parsing and constant-folding rules.

## Integration points
DejaGnu action: compile { target { c || c++11. Target or language gating appears in { c || c++11. The integration contract is the inline `dg-*` expectations in Wno-attributes-2.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The case spans both C and C++ parsing modes, which raises the chance of language-version-specific drift. Attribute parsing is central here, so namespace spelling, ignored-attribute policy, or inline attribute semantics can change the expected diagnostics.

## Test/build signals
Build/test signals are entirely declarative: 55 source lines, 1 dg-do markers, 9 dg-warning markers.
