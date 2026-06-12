# Chunk Research: chunk_e3df049e5774_0002

Source path: `sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.msvc/double_fixed_precision_to_chars_test_cases_3.hpp`
Line range: 2704-5529

## Scope

This chunk is a middle slice of the libc++ MSVC-derived `std::to_chars` floating-point conformance data for `double` values formatted with `chars_format::fixed` and an explicit precision. It is part of the inline constexpr array `double_fixed_precision_to_chars_test_cases_3[]`, whose element type is `DoublePrecisionToCharsTestCase`.

The content is data-only. There are no functions, classes, branches, loops, local variables, or runtime statements in this range. The visible data consists of C++ aggregate initializers containing:

- a hexadecimal floating-point `double` literal,
- `chars_format::fixed`,
- an integer precision,
- the exact expected decimal output as adjacent string literals.

The requested line range starts at line 2704, which is the final string fragment and closing brace for the previous test case `0x1.d14f7ef9a1bacp-795`. It then contains complete cases for binary exponents `p-794` through `p-482`, and ends inside the expected-output string for the next case beginning at line 5525, `0x1.ca4a36bac00c0p-481`.

## APIs And Data Defined

The file-level API is:

- `inline constexpr DoublePrecisionToCharsTestCase double_fixed_precision_to_chars_test_cases_3[]`

Within this chunk, 314 case initializers begin, but only 313 are complete inside the requested range. The complete chunk-local cases span:

- first complete case: `{0x1.6eb9675837dcfp-794, chars_format::fixed, 846, ...}`
- last complete case: `{0x1.fc7c669e372e1p-482, chars_format::fixed, 534, ...}`

The line range also includes two boundary fragments:

- line 2704 closes the prior `p-795` case whose header and most expected-output fragments are outside this chunk;
- lines 5525-5529 begin the `p-481` case but do not include its full expected string or closing `},`.

All complete entries use `chars_format::fixed`. Their precision values generally decrease as the binary exponent increases, from the mid-840s near `p-794` down to the low-530s near `p-482`, matching fixed notation for very small positive doubles with many leading fractional zeroes. The expected strings are very long decimal fractions beginning with `"0."` and are split across adjacent string literals for source readability while compiling to one `const char*` string per test case.

## Control Flow

There is no direct control flow in this chunk. The effective runtime flow is supplied by `test.cpp`:

1. `test.cpp` includes `double_fixed_precision_to_chars_test_cases_3.hpp`.
2. Its `main()` iterates `for (const auto& t : double_fixed_precision_to_chars_test_cases_3)`.
3. Each case is passed to `test_floating_to_chars(t.value, t.fmt, t.precision, t.correct)`.
4. `test_floating_to_chars()` ultimately exercises `std::to_chars(first, last, value, chars_format::fixed, precision)`.
5. The common helper tests every buffer size from too small through slightly larger than the expected string, checking `errc::value_too_large` for insufficient buffers, success for sufficient buffers, exact output bytes, and no prefix/suffix buffer clobbering.

For this chunk specifically, the table drives fixed-format conversion paths for tiny positive normalized/subnormal-adjacent magnitude doubles with large requested precisions and long exact decimal tails.

## State And Data Effects

The chunk itself has no mutable state and performs no I/O. Its data affects test state only when consumed by the test driver:

- `value` selects the binary floating-point input to format.
- `fmt` forces fixed notation instead of scientific, general, or hexadecimal output.
- `precision` selects the number of fractional digits requested from `to_chars`.
- `correct` is the byte-for-byte expected output used for equality checks.

Because the data is declared `inline constexpr`, it is compile-time constant test data with external header inclusion semantics. Adjacent string literals are concatenated by the C++ compiler; changing literal boundaries without changing content should not affect behavior, but changing any digit, quote, comma, precision, or initializer brace changes the test contract.

## Dependencies

- `<charconv>` supplies `std::chars_format`.
- `test.hpp` defines `DoublePrecisionToCharsTestCase` as `{ double value; chars_format fmt; int precision; const char* correct; }`.
- `test.cpp` includes this header and consumes `double_fixed_precision_to_chars_test_cases_3[]`.
- The file comments state that these cases are derived from Ulf Adams' Ryu printf tests, specifically the `D2fixedTest AllBinaryExponents` set.
- The surrounding file provides the include guard `DOUBLE_FIXED_PRECISION_TO_CHARS_TEST_CASES_3_HPP`, array declaration, earlier/later table entries, and closing `};`/`#endif`.

## Risks And Invariants

- The data is generated/reference-like conformance material. A single decimal digit edit can create a false implementation failure or hide a real conversion bug.
- The first and last visible records are split by chunk boundaries. Chunk-local syntax checks are invalid unless the previous and next chunks are considered.
- Every complete entry in this chunk must remain ordered as part of the broader AllBinaryExponents sequence. Reordering would still compile but would make file-level auditing against the Ryu source harder.
- The `precision` field must match the expected string length after the decimal point for fixed formatting. A mismatched precision can make a correct `to_chars` implementation appear broken.
- The long strings intentionally contain hundreds of leading fractional zeroes and exact trailing digits. Normalizing, trimming, wrapping with escapes, or converting them to scientific notation would change the expected output.
- Adjacent string literal concatenation is relied on heavily. Missing a quote boundary, trailing comma, or closing brace can corrupt the initializer list beyond the local line where the edit occurs.
- These tests stress buffer-boundary behavior in addition to numeric conversion. Shortening expected strings reduces the tested buffer sizes and weakens underrun/overrun coverage.

## Unresolved Cross-Chunk References

- The full `0x1.d14f7ef9a1bacp-795` test case starts before line 2704; only its final string fragment and closing brace are visible here.
- The full `0x1.ca4a36bac00c0p-481` test case continues after line 5529; this chunk only sees its header and first three expected-output fragments.
- The beginning of the array, include guard, explanatory comments, and first AllBinaryExponents entries are outside this chunk.
- The continuation from `p-480` through larger binary exponents, the closing array brace, and the include guard terminator are outside this chunk.
- The exact upstream generation process and Ryu commit are referenced by comments elsewhere in the file but are not visible in this chunk.
- The concrete implementation under test is outside this file; this chunk only supplies expected outputs for the shared `test_floating_to_chars()` harness.
