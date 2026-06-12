# Chunk Research: chunk_b167777ade51_0004

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 9904-13297

## Scope

This chunk is a middle slice of the generated-looking testcase initializer for `double_scientific_precision_to_chars_test_cases_3`, declared earlier in the same file. The enclosing array is described as Ryu Printf `D2expTest AllBinaryExponents`: values test every binary exponent with randomly generated mantissas.

The visible range contains no standalone functions, macros, classes, loops, or local comments. It contributes `double_to_chars_testcase` entries whose format is consistently `chars_format::scientific`, each with an explicit precision and a long expected decimal scientific-notation string. A quick count over the requested line range finds 900 visible testcase initializer starts, all using `chars_format::scientific`.

The line boundaries split testcase data:

- Line 9904 is the final string fragment of the testcase that begins at line 9898, outside this chunk.
- Line 13297 begins the testcase `{0x1.62c38c686058dp+293, chars_format::scientific, 87, ...}`, whose expected string continues after the chunk.

## APIs And Exports

This chunk defines no API by itself. Its exported surface is indirect through the enclosing `inline constexpr double_to_chars_testcase double_scientific_precision_to_chars_test_cases_3[]`.

Each visible complete testcase uses the `double_to_chars_testcase(double value, chars_format fmt, int precision, const char* correct)` constructor defined near the top of the file. The fields populated by this chunk are:

- `value`: a C++ hexadecimal floating literal, mostly normalized `double` values.
- `fmt`: always `chars_format::scientific`.
- `precision`: an integer precision argument passed to `std::to_chars`.
- `correct`: a string-literal concatenation holding the exact expected output.

The effective consumer is `test01()` near the end of the file. Its `handle_testcases` lambda iterates this array and calls `std::to_chars(buffer, buffer + correct_len, value, fmt, *precision)` because these entries have a precision. It then verifies success, exact output length, byte-for-byte equality with `correct`, and a second failure case using a one-byte-short buffer.

## Control Flow

There is no control flow inside this chunk. Runtime behavior is data-driven by the test harness outside the range.

When `test01()` reaches this array, each row follows the same path:

1. Structured binding extracts `value`, `fmt`, `precision`, and `correct`.
2. `strlen(correct)` determines the exact required output length.
3. A stack `char buffer[1024]` is passed to `std::to_chars` with exactly enough room.
4. The harness expects `errc{}`, a returned pointer equal to `buffer + correct_len`, and `memcmp(buffer, correct, correct_len) == 0`.
5. The harness retries with `buffer + correct_len - 1` and expects `errc::value_too_large` with the pointer at the end of the supplied short range.

The visible data drives scientific-format precision conversion across a long exponent progression. The early visible entries cover very small negative decimal exponents, for example binary exponents around `p-606` and expected outputs around `e-183`. Through the middle of the range, the binary exponents increase toward ordinary small magnitudes. Near the end, the visible rows have positive binary exponents around `p+280` to `p+293`, with expected decimal exponents around `e+84` to `e+88`.

## State And Data

The chunk is immutable compile-time test data. It does not mutate state, allocate memory, perform I/O, or call functions locally.

The main state encoded by each entry is the contract between a precise binary64 input and the exact scientific decimal string expected from `std::to_chars` at the requested precision. The expected strings are split across adjacent string literals for source readability; C++ concatenates them into one `const char*` string value.

The precision values are not uniform. They are high for tiny magnitudes in the first part of the chunk, roughly in the 470-digit range at the start. They decrease as the tested binary exponent increases: sampled entries around binary exponent `p-442` use precisions around 358-361, around `p-314` use the high 260s/low 270s, around `p-97` use roughly 119, and positive-exponent entries near `p+280` use roughly 82-87.

The expected strings exercise several formatting details:

- Very long scientific significands with exact decimal tails derived from binary64 values.
- Negative and positive decimal exponents.
- Multi-line string-literal concatenation, including cases where the exponent suffix is split across two string literals such as `"e-"` followed by `"160"`.
- Shorter expected strings later in the chunk, including some complete testcase rows on one or two source lines.

## Dependencies

This chunk depends on declarations and harness code outside the requested range:

- Standard headers and `using namespace std` provide `std::to_chars`, `std::chars_format`, `std::errc`, `std::optional`, `strlen`, and `memcmp`.
- `double_to_chars_testcase` defines the row shape and converts the integer precision into `optional<int>`.
- `double_scientific_precision_to_chars_test_cases_3[]` begins before this chunk and ends after it.
- `test01()` calls `handle_testcases(double_scientific_precision_to_chars_test_cases_3)`.
- `VERIFY` comes from `<testsuite_hooks.h>` and turns mismatches into testsuite failures.

The data provenance is explicitly tied to the Ryu Printf test corpus noted at the array declaration. Correctness therefore depends on the expected strings matching the Ryu-generated/reference results for the exact binary64 literals and precision values.

## Risks And Edge Cases

Manual edits are high risk. A one-digit change in a long `correct` string, a changed precision, or a mistyped hexadecimal floating literal would still compile but silently alter the conformance expectation.

The first and last requested lines are not independent C++ constructs. Editing this chunk without adjacent context can corrupt the testcase that starts before line 9904 or the testcase that continues after line 13297.

The 1024-byte harness buffer is large enough for the visible expected strings, but the longest early entries in this array are close enough to hundreds of bytes that any future increase in precision should be checked against that fixed buffer.

Because the expected outputs are exact scientific strings, they are sensitive to rounding, exponent formatting, trailing zero behavior, and the semantics of `to_chars` precision for `chars_format::scientific`. These rows are intended to catch implementation drift in those areas.

Hexadecimal floating literals require compiler support for exact binary literal parsing. Any port or mode that changes parsing, `double` width, or `std::to_chars` availability would affect this test outside the local data itself.

## Unresolved Cross-Chunk References

- The declaration of `double_scientific_precision_to_chars_test_cases_3[]`, its provenance comment, and its first entries are before this range.
- The testcase started at line 9898 is only closed at line 9904 inside this chunk.
- The testcase started at line 13297 continues after this chunk.
- The closing brace of the array and later entries for additional binary exponents are outside this range.
- The `test01()` harness and `main()` are much later in the file.
- The actual `std::to_chars` implementation under test is outside this testsuite source file.
