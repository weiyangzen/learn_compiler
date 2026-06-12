# Research: sources/gcc/gcc/m2/gm2-compiler/M2Students.def

## Purpose
`M2Students` exposes style and pedagogy checks aimed at common student mistakes. It is a warning-oriented helper rather than a core semantic module.

## Important APIs/data structures
The public API is small: `CheckVariableAgainstKeyword(tok, name)` and `StudentVariableCheck`. The interface imports `SYSTEM.ADDRESS` and `NameKey.Name`, which suggests some naming-policy checks and possibly C-string or option wiring in the implementation.

## Control flow
The likely flow is that declaration or identifier-processing code calls `CheckVariableAgainstKeyword` as names are introduced, and a higher-level pass invokes `StudentVariableCheck` to run broader style checks when the style-warning option is enabled.

## Dependencies
Explicit dependencies are `NameKey.Name` and `SYSTEM.ADDRESS`. Hidden dependencies include style-checking option state, symbol tables, and the diagnostic subsystem.

## Integration points
This module integrates with variable declaration handling and warning emission. It is probably gated by `M2Options.StyleChecking` or similar student-warning flags.

## Risks
Style checks are easy to make noisy. If invoked in the wrong contexts or without option gating, the module could generate excessive warnings or false positives, especially around identifiers that intentionally shadow keywords in non-reserved ways.

## Test/build signals
The interface signals a focused role: keyword-adjacent variable-name checks and broader student-variable analysis. Validation should include warning presence when style checking is enabled and silence when it is disabled.
