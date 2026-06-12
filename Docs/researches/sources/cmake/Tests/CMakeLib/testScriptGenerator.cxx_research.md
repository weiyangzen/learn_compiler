# Research: sources/cmake/Tests/CMakeLib/testScriptGenerator.cxx

## Purpose
This file regression-tests `cmScriptGenerator::Quote`. It ensures generated quoted strings choose safe CMake bracket delimiters or ordinary quotes based on the input payload.

## Important APIs/Data Structures
- `cmScriptGenerator::Quote(input).str()`: sole API under test.
- Local `TEST_QUOTE` macro wrapping `ASSERT_EQUAL`.
- Helper `quote()` grouped under `runTests`.

## Control Flow
- `quote()` feeds several edge-case strings into `cmScriptGenerator::Quote`, including embedded quotes, backslashes, dollar signs, and delimiter-conflicting sequences like `$]=]`.
- Each case compares the emitted string literal against the expected quoted form.
- `testScriptGenerator` invokes `runTests` with only the `quote` helper.

## Dependencies
- `cmScriptGenerator.h`.
- `testCommon.h`.
- Standard string header.

## Integration Points
- Encodes quoting rules needed when generated CMake scripts embed arbitrary text without accidental variable expansion or bracket termination.
- Exercises the string-returning interface rather than integrating with a larger generator pipeline.

## Risks
- Coverage is focused on delimiter selection and escaping only; it does not verify generated scripts round-trip through an actual CMake parser.
- New quoting strategies could require updating all exact-string expectations.

## Test/Build Signals
- Uses `runTests`; a failing quote case causes the test executable to return failure.
- Assertions are exact-string based, so diagnostics point to the mismatched case through the helper name.
