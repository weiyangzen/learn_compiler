# Research: sources/flex/src/flexint.h

## Purpose
This header layers fallback integer limit definitions on top of the shared flex integer typedefs. It ensures internal code can rely on fixed-width-style types and associated min/max macros even on less capable toolchains.

## Important APIs/data structures
- Includes `flexint_shared.h` for the actual typedef selection.
- Provides fallback definitions for `INT8_MIN`, `INT16_MAX`, `UINT32_MAX`, `INT_MAX`, and `SIZE_MAX`.

## Control flow
- Preprocessor-only flow selects or defines missing limit macros.
- Also forces `__STDC_LIMIT_MACROS` for C++ environments before integer headers.

## Dependencies
- Depends on `flexint_shared.h` and whatever system integer headers it chooses.

## Integration points
- Used by internal modules that need predictable width and limit macros during table generation and serialization.

## Risks
- Portability headers of this kind can become stale as compiler ecosystems evolve, though the logic here is conservative.

## Test/build signals
- Its existence shows flex still targets environments where integer header support cannot be taken for granted.
