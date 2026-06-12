# Research: sources/cmake/Source/cmStringAlgorithms.cxx
## Purpose
Implements common string utility functions used throughout CMake, including trimming, quote handling, numeric formatting/parsing, concatenation helpers, and join overloads.

## Important APIs/Data Structures
Important functions are `cmStrCaseEq`, `cmTrimWhitespace`, `cmStripWhitespace`, `cmRemoveQuotes`, `cmEscapeQuotes`, `cmCatViews`, the numeric `cmAlphaNum` constructors, and the `cmStrTo*` conversion helpers. `MakeDigits` is the local formatting helper that writes scalar values into `cmAlphaNum::Digits_`.

## Control Flow
Whitespace and quote helpers scan views and produce either trimmed strings or subviews. `cmCatViews` first totals sizes, optionally steals the rvalue string with the best capacity, then copies all views into the final buffer. Numeric parse helpers use `strto*` functions plus `errno`/end-pointer checks to require full-string numeric matches.

## Dependencies
Depends on `cmStringAlgorithms.h`, C stdlib parsing/formatting routines, `cmsys/String.h` for ASCII character classification helpers, and the standard library.

## Integration Points
These functions back many higher-level string operations in CMake, especially `cmStrCat` and the numeric conversions declared in the header.

## Risks
`cmStrCaseEq` is explicitly ASCII-oriented, so non-ASCII case folding is not guaranteed. The capacity-reuse optimization in `cmCatViews` is performance-oriented but subtle, and the unsigned parsers silently reject leading `-` rather than delegating to standard-library wraparound behavior.

## Test/Build Signals
Good signals include unit coverage for whitespace-only inputs, quoted strings, embedded quotes, overflow/invalid numeric strings, and concatenation where one input is an rvalue string with spare capacity.
