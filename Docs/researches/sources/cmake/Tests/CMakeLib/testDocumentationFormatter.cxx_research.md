# Research: sources/cmake/Tests/CMakeLib/testDocumentationFormatter.cxx

## Purpose
Regression suite for `cmDocumentationFormatter::PrintFormatted`, covering wrapping, whitespace normalization, paragraph handling, preformatted blocks, and indentation levels.

## Important APIs/Data Structures
- `cmDocumentationFormatter`.
- `TestCases = std::initializer_list<std::pair<std::string, std::string>>`.
- Test functions `testPrintFormattedNoIndent`, `testPrintFormattedIndent2`, and `testPrintFormattedIndent10`.

## Control Flow
- Each test function defines a table of input text and expected formatted output for a particular indentation setting.
- Iterates cases, formats into `std::ostringstream`, and compares exact strings with `ASSERT_EQUAL`.
- Aggregates via `runTests()` in `testDocumentationFormatter()`.

## Dependencies
- Includes `<cmDocumentationFormatter.h>`, `sstream`, `string`, and `testCommon.h`.

## Integration Points
- Protects help/documentation text formatting logic used when rendering command docs or CLI help output.
- The explicit expected strings document paragraph and preformatted-block semantics that other doc-generation code likely relies on.

## Risks
- Exact-string formatting tests are intentionally brittle; small wrapping policy changes create large diffs.
- Output depends on the formatter’s wrapping width defaults, so hidden configuration changes can ripple here.

## Test/Build Signals
- Aggregated under `CMakeLibTests`.
- Coverage is partitioned by indentation level, showing indentation is a first-class formatting parameter.
