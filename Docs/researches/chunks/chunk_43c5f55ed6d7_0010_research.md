# Chunk Research: chunk_43c5f55ed6d7_0010

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 29929-32639

## Scope

This chunk is a data-only slice of the C++17 libstdc++ `std::to_chars` double tests. It starts inside the expected-output string for the `{1e+227, chars_format::fixed, 0, ...}` testcase in `double_fixed_precision_to_chars_test_cases_2[]`, includes the end of that table, and then enters `double_fixed_precision_to_chars_test_cases_3[]`.

The visible content covers fixed-format, precision-specified double conversions:

- Tail of `double_fixed_precision_to_chars_test_cases_2[]`: large positive decimal powers from the partial `1e+227` entry through `1e+308`, all using `chars_format::fixed` with precision `0`.
- Start of `double_fixed_precision_to_chars_test_cases_3[]`: Ryu `d2fixed_test.cc` "AllBinaryExponents" cases, beginning with very small/subnormal hexadecimal floating literals from `0x0.63b831e8bd9d7p-1022` through a partially visible `0x1.7342806f62711p-820`, all using `chars_format::fixed` with explicit precisions around `1074` down to `872`.

The chunk contains no executable statements or function definitions.

## APIs And Data Defined

- The data type is `double_to_chars_testcase`, declared earlier in the file with fields:
  - `double value`
  - `chars_format fmt`
  - `optional<int> precision`
  - `const char* correct`
- Each complete entry in this range uses the constructor shape `double_to_chars_testcase(double, chars_format, int, const char*)`.
- `double_fixed_precision_to_chars_test_cases_2[]` is closed at line 30255. This chunk contributes the final string fragments for `1e+227` plus 81 complete entries for `1e+228` through `1e+308`.
- `double_fixed_precision_to_chars_test_cases_3[]` is declared at line 30257. This chunk contains its introductory comments and 204 visible initializer starts, from line 30261 through line 32632. The final visible entry continues after the requested range.
- All visible testcases use `chars_format::fixed`; no scientific, general, or hex-format `to_chars` tests are introduced in this chunk.
- Expected outputs are stored as adjacent C string literals. The compiler concatenates them into a single `const char*` per testcase.

## Control Flow

There is no local control flow in the requested range. Runtime behavior is provided later by `test01()`:

1. A generic `handle_testcases` lambda iterates over each constexpr testcase array.
2. For entries with `precision`, it calls `std::to_chars(buffer, buffer + correct_len, value, fmt, *precision)`.
3. It verifies success, exact pointer advancement, and byte-for-byte equality with `correct`.
4. It repeats the same conversion into a buffer one byte too small and verifies `errc::value_too_large` with the returned pointer at the end of the short buffer.
5. `double_fixed_precision_to_chars_test_cases_2[]` and `double_fixed_precision_to_chars_test_cases_3[]` are both passed to that lambda.

For this chunk, the effective tested path is therefore fixed-format double-to-decimal formatting with explicit precision, plus the too-small-buffer error path for the same inputs.

## State And Data Effects

- The arrays are `inline constexpr`, so the chunk contributes compile-time constant test data with external inline-variable semantics suitable for this single translation unit.
- The chunk mutates no state directly.
- At test runtime, these constants drive stack buffer sizes via `strlen(correct)`, stack buffer initialization with `memset`, and comparison length for `memcmp`.
- The `precision` field is always engaged for visible complete entries, so the no-precision `to_chars` overload is not exercised by this chunk's cases.
- The expected strings encode the exact decimal expansion or rounded fixed result required for each binary64 input and precision.

## Dependencies

- Standard/library dependencies declared earlier: `<charconv>` for `std::to_chars`, `std::chars_format`, `std::to_chars_result`, and `std::errc`; `<optional>` for `std::optional<int>`; `<cstring>` for `strlen`, `memset`, and `memcmp`; `<limits>` and `<cfloat>` for other testcase regions.
- Test dependency: `<testsuite_hooks.h>` supplies `VERIFY`.
- Language/runtime requirements from file directives: C++17, IEEE floating-point support, and a 32-bit-or-larger target.
- The decimal expectations are imported from the broader MSVC STL/Ryu testcase corpus; the `double_fixed_precision_to_chars_test_cases_3[]` comments specifically identify Ryu Printf `d2fixed_test.cc` `D2fixedTest AllBinaryExponents`.

## Risks And Invariants

- Both chunk boundaries are syntactically incomplete. Line 29929 is inside the string literal sequence for the testcase that begins at line 29927, and line 32639 is inside the string literal sequence for the testcase that begins at line 32632.
- Positional integrity matters. Removing or inserting a comma, brace, or string literal fragment can corrupt the surrounding array initializer and shift later test coverage.
- Adjacent string literal concatenation is intentional. Formatting tools must not insert separators that break concatenation, and manual edits must preserve all digit fragments in order.
- Expected decimal strings are extremely long, especially for `fixed` precision near 1000 decimal places. A single digit error changes the byte-for-byte `memcmp` result.
- The chunk exercises edge values that are easy to mishandle: maximum finite-scale decimal powers near `1e+308`, subnormal/near-minimum binary64 values, very large requested fixed precisions, and buffer-size failure behavior.
- The exact stack buffer size is `correct_len`; there is no null terminator included in the verification buffer. This is intentional because `to_chars` does not write a terminator, but it means expected lengths must remain exact.
- Portability depends on hexadecimal floating literals and IEEE binary64 semantics matching the testcase assumptions.

## Unresolved Cross-Chunk References

- The beginning of `double_fixed_precision_to_chars_test_cases_2[]` is before this range, including its declaration and earlier fixed-precision cases.
- The testcase `{1e+227, chars_format::fixed, 0, ...}` begins before the requested range.
- `double_fixed_precision_to_chars_test_cases_3[]` continues after line 32639 through later binary-exponent cases.
- The struct declaration, includes, `using namespace std`, and helper constants are earlier in the file.
- The consuming `test01()` function and `main()` are much later in the file.
- Other fixed-precision arrays (`_1`, `_4`) and non-fixed testcase groups are outside this chunk but are part of the same final test executable.
