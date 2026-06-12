# Research: sources/cmake/Source/cmCMakeString.hxx

## Purpose
Declares `cm::CMakeString`, a thin, chainable string utility class shared by the CMake `string()` command implementation and `$<STRING>` generator expressions. It centralizes a large set of string operations behind a single wrapper type that can borrow or own string storage.

## Important APIs/Data Structures
- `class cm::CMakeString` with `cm::String String_` as the backing store.
- Constructors accept `std::string`, `cm::string_view`, `cm::String`, `cmValue`, and a `string_range` for joined construction.
- Conversion APIs: `view()`, implicit `cm::string_view`, implicit `std::string const&`, `Size()`, `Length()`.
- Operation enums: `CompOperator`, `FindFrom`, `Regex`, `MatchItems`, `StripItems`, `QuoteItems`, `UTC`, `UUIDType`, `Case`.
- Mutation/query APIs: `Compare`, `Find`, `Replace`, `Match`, `Append`, `Prepend`, `ToLower`, `ToUpper`, `Substring`, `Strip`, `Quote`, `Repeat`, `Hash`, `FromASCII`, `ToHexadecimal`, `MakeCIdentifier`, `Random`, `Timestamp`, `UUID`.
- Static members: `RandomDefaultAlphabet`, `Seeded`.

## Control Flow
- The header establishes a fluent API design: most mutators return `CMakeString&`, allowing chained transformations.
- Several lightweight methods are inlined: constructors, assignment operators, append/prepend, case conversion, `Find`, `MakeCIdentifier`, and the default overload of `Random`.
- Nontrivial validation and external-tool interactions are deferred to the `.cxx` file.
- Range-based constructors and append/prepend overloads route through `cmJoin`, which means list-like input is normalized before storage.

## Dependencies
- `cmString.hxx`, `cmValue`, `cmList`, `cmRange`, `cmStringAlgorithms`, `cmSystemTools`.
- Forward declaration of `cmMakefile` for regex operations that need access to CMake match variables.

## Integration Points
- The type is explicitly documented as supporting both the `string()` command and `$<STRING>` generator expressions.
- `cmValue` constructor makes it easy to wrap CMake variable values without extra copying.
- `cmMakefile*` parameters on regex functions let callers connect string operations to current policy and match-variable state.

## Risks
- Implicit conversions to `cm::string_view` and `std::string const&` make the class ergonomic, but can hide ownership/borrowing assumptions.
- A `cmValue` constructor dereferences `*value`, so callers must not pass null `cmValue`.
- The public API advertises exception-throwing behavior for several operations, requiring careful catch/translation in command handlers.

## Test/Build Signals
- Header-only behavior worth covering includes range joining, chainability, implicit conversions, and borrowed-string lifetime assumptions.
- Build coupling is moderate: most users only need the declaration, but full functionality requires the implementation’s regex/hash/timestamp/UUID dependencies.
