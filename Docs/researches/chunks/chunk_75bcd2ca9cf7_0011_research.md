# Chunk Research: chunk_75bcd2ca9cf7_0011

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`  
Line range: 32640-35437

## Scope

This chunk is a middle slice of the oversized GCC/libstdc++ `std::to_chars` tests for `double`. The visible code is data-only C++ initializer content inside:

`inline constexpr double_to_chars_testcase double_fixed_precision_to_chars_test_cases_3[]`

The surrounding declaration begins earlier at line 30257. Comments at lines 30258-30260 identify the table as the Ryu Printf `d2fixed_test.cc` `D2fixedTest AllBinaryExponents` set, with randomly generated mantissas intended to cover every binary exponent.

Within this chunk, the complete entries run from line 32643 through line 35430. Lines 32640-32642 are only the tail of the previous testcase, and lines 35431-35437 are only the start of the next testcase.

## APIs And Data Shape

The chunk populates `double_to_chars_testcase`, declared near the top of the file with these fields:

- `double value`
- `chars_format fmt`
- `optional<int> precision`
- `const char* correct`

Every complete testcase in this chunk uses the four-argument constructor form:

`{hex-double-literal, chars_format::fixed, precision, expected-decimal-string}`

The API under test is not called in this chunk. The table is later consumed by `test01()`, whose generic `handle_testcases` lambda iterates over each testcase and calls `std::to_chars(buffer, buffer + correct_len, value, fmt, *precision)` whenever `precision` is present.

## Testcase Content

The complete visible testcase sequence contains 300 fixed-format precision cases. It starts at:

- line 32643: `0x1.a34800bb3cdccp-819`, `chars_format::fixed`, precision `869`

and ends at:

- line 35423: `0x1.8664d335d8f63p-520`, `chars_format::fixed`, precision `572`

The sequence walks upward through binary exponents from roughly `p-819` through `p-520`. Most values are normalized hexadecimal floating literals with a randomized significand. The expected strings are exact fixed decimal renderings beginning with `0.` and many leading zeroes, followed by long decimal expansions ending in powers-of-two-derived tails such as `...15625`, `...3125`, or `...625`.

Precision values generally decrease as the binary exponent increases, because fewer fractional decimal places are needed to expose the exact fixed representation at larger magnitudes. In this range they move from the high 860s down to the low 570s.

## Control Flow

There is no executable control flow in the chunk itself; it is a contiguous initializer-list segment. The runtime flow involving this data is outside the chunk:

1. `main()` calls `test01()`.
2. `test01()` calls `handle_testcases(double_fixed_precision_to_chars_test_cases_3)`.
3. For each entry, `correct_len = strlen(correct)` determines the exact expected output length.
4. A stack buffer of `correct_len` bytes is zeroed.
5. `std::to_chars` is called with the exact-size output range and fixed precision.
6. The test verifies success, pointer advancement by `correct_len`, and byte-for-byte equality with `correct`.
7. The same conversion is retried with one byte less capacity and must return `errc::value_too_large` with `ptr` at the end of the short buffer.

The long strings in this chunk therefore affect both correctness of decimal digit generation and error-path buffer sizing.

## State And Invariants

The visible state is immutable compile-time test data:

- The array is `inline constexpr`, so entries are compile-time constants and shared across translation units if included, though this is a standalone testsuite source.
- Each `correct` value is a concatenation of adjacent string literals, relying on C++ literal concatenation.
- The `precision` integer is required for all entries in this chunk; none use `nullopt`.
- The decimal string length is not stored separately. It is computed at runtime with `strlen(correct)`.

Important local invariants:

- The expected string must exactly match the decimal output for the hex literal at the stated fixed precision.
- The precision and expected string must agree: too few or too many fractional digits changes both the success comparison and the short-buffer failure expectation.
- Each initializer must stay syntactically aligned with the containing array; missing commas, quote breaks, or braces in any chunk break the whole file.

## Dependencies

Visible dependencies from this chunk and its consumers:

- `<charconv>` for `std::to_chars`, `std::to_chars_result`, `std::chars_format`, and `std::errc`.
- `<cstring>` for `strlen`, `memset`, and `memcmp` in the later test driver.
- `<optional>` for `optional<int>` precision storage in `double_to_chars_testcase`.
- `<testsuite_hooks.h>` for `VERIFY`.
- Target constraints at file top require C++17, IEEE floating point, and at least 32-bit size support.

The data also depends conceptually on the Ryu/MSVC STL expected-output corpus used to generate these exact decimal strings.

## Risks

- The chunk boundaries split testcases. Lines 32640-32642 and 35431-35437 are not independently meaningful and must be merged with adjacent chunks for whole-file analysis.
- The table is highly sensitive to transcription errors. A one-digit edit in any expected string can either create a false regression or mask a real conversion bug if regenerated incorrectly.
- Some expected strings are hundreds of characters long, so manual review by visual inspection is unreliable.
- These cases exercise very small positive finite doubles in fixed format. They stress leading-zero generation, exact rounding at high precision, and buffer-size accounting.
- The exact-size stack buffer in `test01()` depends on `correct_len`; unusually long strings increase stack use, though this testsuite already assumes large generated literals and `size32plus`.
- This chunk contains only positive values and fixed formatting. It does not by itself cover sign handling, scientific/general/hex formatting, NaN/Inf handling, or non-precision overload behavior.

## Unresolved Cross-Chunk References

- The containing array declaration and header comment are before this chunk, starting at line 30257.
- The testcase that begins at line 32632 is only completed at lines 32640-32642 in this chunk; its value and precision are outside this chunk.
- The testcase that starts at line 35431 continues after line 35437; its expected string and closing initializer are outside this chunk.
- The end of `double_fixed_precision_to_chars_test_cases_3[]` is outside this chunk, before line 41042 where the next fixed-precision table starts.
- The runtime consumer `test01()` and `main()` are outside this chunk at lines 56981-57028.
