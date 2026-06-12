# Research: sources/gcc/gcc/testsuite/c-c++-common/Wno-attributes-3.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wno-attributes. It uses the Wno-attributes-3 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c++/101940.

## Important APIs/data structures
- The file intentionally stays minimal and uses only implicit scalar declarations and the testsuite directives to trigger the target warning.

## Control flow
The file has no substantive function body and instead relies on declarations, initializers, or directives to trigger diagnostics. Most coverage is expressed through static initializers, declarations, or single expressions instead of deeper statement flow.

## Dependencies
The case is mostly self-contained and depends on the testsuite harness plus the front end's built-in parsing and constant-folding rules.

## Integration points
DejaGnu action: compile. Additional harness options: -Wno-attributes=___::, -Wno-attributes=c::____, -Wno-attributes=____::____, -Wno-attributes=c@::attr, -Wno-attributes=c2::@tr. Target or language gating appears in *-*-*. The integration contract is the inline `dg-*` expectations in Wno-attributes-3.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The main risk is diagnostic churn: small parser or warning-heuristic changes can alter message wording or source location matching.

## Test/build signals
Build/test signals are entirely declarative: 9 source lines, 1 dg-do markers, 5 dg-additional-options markers, 1 dg-error markers.
