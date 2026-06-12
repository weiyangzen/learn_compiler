# Research: sources/gcc/gcc/ada/gcc-interface/ada.h

## Purpose
Provides small C preprocessor utilities that emulate a few Ada idioms for the manually maintained C headers in the GNAT GCC interface.

## Important APIs/Data Structures
- `INLINE`: maps to `static inline` under GCC or `static` otherwise.
- `CAT(A,B)`: token concatenation helper with ANSI and traditional-C branches.
- `SUBTYPE(SUBTYPE, TYPE, FIRST, LAST)`: defines a C typedef plus `__First`/`__Last` constants.
- `IN(VALUE, SUBTYPE)`: range-membership predicate based on `SUBTYPE`.

## Control Flow
- Pure macro header; no runtime control flow.
- Preprocessor conditionals choose GCC-friendly `INLINE` and ANSI-compatible token concatenation forms.
- `SUBTYPE` and `IN` let other GNAT headers encode Ada subtype/range logic directly in C.

## Dependencies
- None beyond the C preprocessor and the consumer headers that use these macros.

## Integration Points
- Used by manually translated headers like `elists.h` and other C declarations that mirror Ada packages.
- Helps keep C-side helpers readable and semantically close to their Ada originals.

## Risks
- Macro-heavy interfaces can hide subtle precedence or naming issues.
- Since it is foundational, changes here can affect many generated/manual bridge headers at once.

## Test/Build Signals
- Validation is indirect: dependent headers must compile cleanly and inline accessors must behave correctly.
- Range-related regressions typically surface in GCC-interface code that uses `SUBTYPE`/`IN` abstractions.
