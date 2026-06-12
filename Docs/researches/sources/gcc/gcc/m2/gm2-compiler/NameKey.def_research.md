# Research: sources/gcc/gcc/m2/gm2-compiler/NameKey.def

## Purpose
`NameKey` is the compiler's global string interning service. It maps textual identifiers to durable numeric keys so the rest of the front end can compare and store names cheaply.

## Important APIs/data structures
The principal data structure is `Name = CARDINAL`, with `NulName = 0` reserved as an invalid sentinel. The API covers interning from Modula-2 arrays and C strings (`MakeKey`, `makekey`), reverse lookup (`GetKey`, `KeyToCharStar`, `CharKey`, `LengthKey`), existence tests (`IsKey`), display (`WriteKey`), and case-insensitive comparison (`IsSameExcludingCase`).

## Control flow
Callers intern text when they first need a stable identifier, then carry `Name` keys through parsing, symbol tables, diagnostics, and token logic for the rest of compilation. Reverse lookup is only needed when emitting diagnostics or generated output.

## Dependencies
The interface depends on `SYSTEM.ADDRESS` for C-string interoperability. Beyond that, it is a foundational service used by many other listed modules.

## Integration points
`M2Reserved`, diagnostics, symbol builders, output modules, style checkers, and spelling-hint logic all depend on `NameKey`. It is effectively one of the lowest-level contracts in the front end.

## Risks
Because keys are global and long-lived for the duration of compilation, bugs here corrupt many subsystems at once. `NulName` semantics and case-insensitive comparison policy are especially important for correctness.

## Test/build signals
The interface exposes both forward and reverse mappings plus case-insensitive comparison, giving clear validation targets. Successful builds depend on stable interning, deterministic key reuse for identical strings, and correct recovery of original text.
