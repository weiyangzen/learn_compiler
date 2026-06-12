# Research: sources/cmake/Tests/CMakeLib/testStringAlgorithms.cxx

## Purpose
This file is a direct assertion-based test program for free string utility functions in `cmStringAlgorithms.h`. It covers trimming, quote removal/escaping, joining, tokenization, concatenation, wrapping, prefix/suffix checks, integer parsing, and compile-time literal length.

## Important APIs/Data Structures
- Local lambdas `assert_ok` and `assert_string` implement the reporting framework.
- Tested APIs include `cmTrimWhitespace`, `cmRemoveQuotes`, `cmEscapeQuotes`, `cmJoin`, `cmTokenize`, `cmTokenizedView`, `cmStrCat`, `cmWrap`, `cmHasPrefix`, `cmHasSuffix`, `cmHasLiteralPrefix`, `cmHasLiteralSuffix`, `cmStrToLong`, `cmStrToULong`, `cmStrToLongLong`, `cmStrToULongLong`, and `cmStrLen`.
- Uses `std::vector<std::string>` and `std::vector<cm::string_view>` as expected token sequences.

## Control Flow
- `testStringAlgorithms` initializes a `failed` counter and then executes themed test blocks sequentially.
- Each block feeds representative inputs into one algorithm and reports “Passed” or “Failed” immediately.
- Some tests validate parsing numerically by round-tripping through `std::istringstream`.
- The final return value is the number of failed checks.

## Dependencies
- `cmStringAlgorithms.h`.
- `cm/string_view` and `cmext/string_view`.
- Standard IO, stream, string, vector, and utility headers.

## Integration Points
- Exercises the algorithm layer as standalone functions rather than via higher-level wrappers.
- Demonstrates interoperability with both owning strings and non-owning string views.
- `cmStrCat` tests include move-based accumulation, documenting an efficiency-oriented API expectation.

## Risks
- Because the program uses its own mini harness instead of `runTests`, consistency of output style differs from nearby tests.
- Coverage is input-sample based and does not exhaust unusual Unicode, locale, or numeric-overflow cases.
- The move-preservation check for `cmStrCat` assumes buffer/capacity stability across many concatenations; implementation changes could alter that expectation.

## Test/Build Signals
- Prints `Passed:` or `Failed:` lines for every check.
- Returns an integer count of failures instead of a boolean status.
- On string mismatches it prints both expected and generated values for immediate diagnosis.
