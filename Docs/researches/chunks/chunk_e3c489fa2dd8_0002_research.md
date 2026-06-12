# Chunk Research: chunk_e3c489fa2dd8_0002

Source path: `sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.msvc/double_general_precision_to_chars_test_cases.hpp`  
Line range: 3706-5063

## Scope

This chunk is the final slice of a libc++/MSVC `charconv` precision test-case header for `double` values formatted with `std::chars_format::general`. It is data-only: it contains entries in the `inline constexpr DoublePrecisionToCharsTestCase double_general_precision_to_chars_test_cases[]` array, the array terminator, and the header guard close.

The range starts in the middle of the expected-output string for the initializer that begins at line 3705, so the first visible two string fragments are a cross-chunk continuation. After that, this slice contains 406 complete initializer starts. Most are high-magnitude finite `double` cases with precision `309`, followed by targeted historical UCRT rounding cases with smaller precisions.

## APIs And Data Surface

The chunk contributes test data to the public test fixture array:

- Each initializer has the shape `{double_literal, chars_format::general, precision, expected_string}`.
- The `double_literal` values are mostly hexadecimal floating literals such as `0x1.3d3e2388029bcp+395`, preserving exact binary64 inputs without decimal parsing ambiguity.
- The format field is always `chars_format::general`.
- The precision field is usually `309`, exercising very long decimal rendering for large positive finite doubles.
- Expected outputs are adjacent C string literals split across lines. The compiler concatenates them into one expected result string.
- The chunk closes `double_general_precision_to_chars_test_cases[]` at line 5061 and closes `DOUBLE_GENERAL_PRECISION_TO_CHARS_TEST_CASES_HPP` at line 5063.

The primary API consumer is the surrounding `charconv` test harness, which iterates `DoublePrecisionToCharsTestCase` records and verifies that `std::to_chars` with general format and explicit precision produces exactly the expected character sequence.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is inherited from the test driver outside this file:

1. The test includes this header and obtains the constexpr array.
2. The harness iterates the array entries.
3. For each entry, it calls `std::to_chars` for the stored `double`, `chars_format::general`, and precision.
4. The generated character span is compared with the expected string literal from the entry.

Within this chunk, ordering is still meaningful test design. The main sequence walks upward through very large exponents, generally in adjacent or near-adjacent binary64 pairs bracketing decimal powers. The final block switches from generated edge-coverage data to explicitly commented regression cases for UCRT rounding behavior.

## State And Invariants

- This chunk defines no mutable state, functions, classes, templates, or macros.
- The state it contributes is compile-time constant array data.
- All complete entries in the range are positive finite doubles; special values, signs, subnormals, and smaller precision sweeps are covered in earlier chunks.
- The long `precision == 309` cases stress the largest useful decimal precision region for binary64 `double` output. Expected strings often have 100-300 decimal digits and may be split into two or three source string literals for readability.
- The sequence reaches `0x1.fffffffffffffp+1023`, the maximum finite double, with precision `309` and the expected full decimal integer spelling.
- Lines 5031-5052 repeatedly test `0x1.88e2d605edc3dp+345` at precisions `105`, `19` down through `1`, checking rounding transitions from a full fixed-style integer string to scientific notation outputs such as `1e+104`.
- Lines 5054-5060 add more UCRT-problem cases, including `0x1.8p+62` at precision `17`, `0x1.0a2742p+17` at precision `6`, and `0x1.f8b0f962cdffbp+205` at precisions `14`, `17`, `51`, and `55`.
- Expected strings are exact golden values. Any digit, exponent sign, trimmed zero, decimal point, or notation choice change is a behavioral test change, not formatting churn.

## Dependencies

- The enclosing header depends on `<charconv>`, `using namespace std`, and `test.hpp` for `DoublePrecisionToCharsTestCase` and helper constants declared before this chunk.
- Correct interpretation depends on the earlier array declaration at line 21 and earlier explanatory comments quoting the C general-format selection rule: fixed notation when the scientific exponent is in the required range, otherwise scientific notation, followed by trailing-zero and decimal-point trimming.
- The test harness outside this header supplies iteration, buffer management, `std::to_chars` invocation, and comparison/reporting.
- The exact input values depend on C++ hexadecimal floating literal support and IEEE-754 binary64 semantics in the compiler used by the libc++ tests.
- The expected outputs encode MSVC/libc++ charconv compatibility decisions, including historical UCRT regression coverage mentioned in comments in this chunk.

## Risks

- The chunk begins mid-initializer. A line-based edit or parser that treats line 3706 as a standalone entry will misread the first visible expected string.
- Long adjacent string literals are easy to corrupt by deleting a quote, comma, digit, or line fragment. Such errors may compile as a different concatenated string and only fail at runtime.
- The data intentionally contains many near-duplicate adjacent literals. Deduplication, rewrapping, or automated normalization can erase boundary cases that test rounding on neighboring binary64 values.
- Precision `309` outputs for very large powers are sensitive to the implementation's general-format rounding and notation-selection rules. A mismatch may indicate a real `to_chars` bug, but can also result from an incorrect golden string.
- The final UCRT regression cases rely on subtle rounding thresholds. They should not be replaced with shorter "equivalent" decimal expectations unless the full test contract is revalidated.
- Because this is a header with an inline constexpr array, syntax damage here can break every including test translation unit rather than a single local function.

## Unresolved Cross-Chunk References

- The initializer that owns lines 3706-3707 begins at line 3705 in the previous chunk with input `0x1.3d3e2388029bbp+395`, `chars_format::general`, and precision `309`.
- The array declaration, type definition, include guard opening, and initial comments are outside this range and must be read from earlier lines for full context.
- Earlier chunks contain the low-magnitude, special-value, negative, subnormal, precision-boundary, and beginning high-exponent cases needed to understand the complete file coverage.
- The actual test runner that consumes `double_general_precision_to_chars_test_cases[]` is outside this header.
- The comments cite UCRT and DevCom-1093399 issues, but the underlying bug reports or original generation scripts for these expected values are not present in this chunk.
