# Research: sources/gcc/gcc/m2/gm2-compiler/M2StateCheck.def

## Purpose
`M2StateCheck` tracks declaration-state constraints such as whether the current context allows variables, constants, types, constant functions, var parameters, or constructors. It exists to catch illegal crossovers like creating a type from a variable declaration context.

## Important APIs/data structures
The core abstract type is `StateCheck`. The API provides lifecycle and stack behavior (`InitState`, `KillState`, `PushState`, `PopState`), inclusion/exclusion toggles for each declaration category (`Incl*`, `Excl*`), and `CheckQualident(tok, s, sym)` for validating a qualified identifier against the current state.

## Control flow
A pass creates a `StateCheck`, toggles allowed categories as it enters declaration regions, optionally snapshots/restores state with push/pop when nesting contexts, and validates seen identifiers against the current mode. This is a classic context-propagation helper for symbol-building passes.

## Dependencies
The definition imports nothing, but it clearly depends on symbol classification and diagnostic machinery through `CheckQualident`.

## Integration points
It is intended for any pass "creating symbols in these blocks," so `P1SymBuild`, `P2SymBuild`, and related declaration builders are the most likely consumers. It also complements semantic checking around constructors and constant expressions.

## Risks
State leakage across nested declaration regions is the main hazard. Because the API is imperative and flag-oriented, forgetting a matching `PopState` or `Excl*` call could permit invalid declarations or over-report errors later.

## Test/build signals
The definition clearly signals intended use through the push/pop API and the category-specific toggles. Good validation includes nested `CONST`/`TYPE`/`VAR` blocks, constructor contexts, and negative cases where `CheckQualident` should reject the symbol class.
