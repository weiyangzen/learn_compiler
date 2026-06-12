# Research: sources/gcc/gcc/d/dmd/common/charactertables.h

## Purpose
This header defines the interface for identifier-character classification tables used by the D front end. It supports multiple identifier policies, including UAX31 and C-language subsets.

## Important APIs/data structures
- `enum class IdentifierTable`: `UAX31`, `C99`, `C11`, `LR`.
- `struct IdentifierCharLookup`
  - `bool (*isStart)(char32_t)`
  - `bool (*isContinue)(char32_t)`
  - `static IdentifierCharLookup forTable(IdentifierTable table)`

## Control flow
The header is declarative. Callers choose a policy enum and obtain a pair of predicate functions through `forTable`, then use those predicates during lexical or identifier validation.

## Dependencies
- Standard `char32_t` support.
- Implementation lives elsewhere; this header only publishes the contract.

## Integration points
- Lexer or identifier-validation code can switch policies without hard-coding character tables.
- Supports compatibility modes beyond the default D identifier rules.

## Risks
- Function-pointer based lookup is simple but relies on the implementation returning the right predicate pair for each table.
- Misclassification affects parsing and symbol identity, making bugs here broad and user-visible.

## Test/build signals
- Signals come from lexer/identifier validation tests across Unicode and C-compatibility modes.
- Regressions appear as accepted invalid identifiers or rejected valid ones.
