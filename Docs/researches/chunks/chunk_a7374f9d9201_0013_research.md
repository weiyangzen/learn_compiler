# Chunk Research: chunk_a7374f9d9201_0013

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 38769-41759

## Scope

This chunk is a data-only slice of the `std::to_chars` double tests. It starts in the middle of `double_fixed_precision_to_chars_test_cases_3[]`, completes that array, then begins `double_fixed_precision_to_chars_test_cases_4[]`.

The visible data covers:

- The tail of `double_fixed_precision_to_chars_test_cases_3[]`: fixed-format, explicit-precision test cases for randomly generated mantissas over every binary exponent. This chunk starts at exponent `+376` and continues through the array's final exponent `+1023`.
- The beginning of `double_fixed_precision_to_chars_test_cases_4[]`: fixed-format, explicit-precision test cases for maximum-mantissa values, which generate long decimal expansions. This chunk starts with the maximum subnormal-ish row `0x0.fffffffffffffp-1022`, continues through normal rows `0x1.fffffffffffffp-1022` to `0x1.fffffffffffffp-966`, and ends inside the expected string for `0x1.fffffffffffffp-965`.

## APIs and Data Surface

- No callable API, type, macro, or function body is defined in this line range.
- The chunk contributes rows to `inline constexpr double_to_chars_testcase` arrays declared elsewhere in the same file:
  - `double_fixed_precision_to_chars_test_cases_3[]`, declared at line 30257.
  - `double_fixed_precision_to_chars_test_cases_4[]`, declared at line 41042.
- Each row uses the four-field constructor shape `{ double value, chars_format fmt, int precision, const char* correct }`.
- All visible rows use `chars_format::fixed`, so they exercise `std::to_chars(first, last, value, chars_format::fixed, precision)`.
- Expected outputs are long adjacent string literals. C++ concatenates them at compile time into one expected decimal representation per row.

The data is not exported as a linker-visible API, but it is part of the libstdc++ testsuite contract for validating fixed-format double conversion.

## Control Flow

There is no direct executable control flow in this chunk. The control flow is supplied later by `test01()`:

1. `test01()` calls `handle_testcases(double_fixed_precision_to_chars_test_cases_3)` and then `handle_testcases(double_fixed_precision_to_chars_test_cases_4)`.
2. `handle_testcases` iterates each `double_to_chars_testcase`.
3. For rows with `precision`, which includes every row in this chunk, it calls `std::to_chars(buffer, buffer + correct_len, value, fmt, *precision)`.
4. It verifies success, verifies that the returned pointer advanced exactly `correct_len`, and compares the buffer bytes with `correct`.
5. It repeats the conversion with a buffer one byte too small and verifies `errc::value_too_large` plus the expected returned pointer.

Thus this chunk drives both successful fixed conversion and output-buffer-too-small failure coverage for very large and very tiny decimal strings.

## State and Invariants

- All state is compile-time immutable table data. There is no mutable state, allocation, I/O, or synchronization in this range.
- `double_to_chars_testcase::precision` is populated for every row here, so the precision overload of `std::to_chars` is always selected.
- The `correct` string length is used as the exact destination buffer size in the harness. Any typo in the expected string changes both the comparison target and the expected `result.ptr` distance.
- `double_fixed_precision_to_chars_test_cases_3[]` entries in this chunk are a dense continuation of binary exponents, beginning at `0x1.92565f524e5acp+376` and ending at `0x1.e4ed787bb244bp+1023`.
- `double_fixed_precision_to_chars_test_cases_4[]` intentionally uses the maximum mantissa pattern to stress the longest fixed decimal paths. Precision decreases as binary exponent increases in the early negative-exponent rows, e.g. `1074` near `p-1022` down to `1017` at the chunk's ending `p-965` row.
- The chunk starts cleanly at a row boundary, but it ends inside a string literal for the `0x1.fffffffffffffp-965` row. That row's complete expected value and closing braces are outside this requested range.

## Dependencies

- Depends on headers and names declared earlier in the file: `<charconv>`, `<optional>`, `<cstring>`, `std::chars_format`, `std::to_chars`, `std::to_chars_result`, `std::errc`, and `VERIFY` from `testsuite_hooks.h`.
- Depends on `double_to_chars_testcase`, whose fields are `double value`, `chars_format fmt`, `optional<int> precision`, and `const char* correct`.
- Depends on C++ hexadecimal floating-point literals preserving the exact intended IEEE double values.
- Depends on the compiler's normal adjacent string-literal concatenation for long expected outputs.
- Runtime validation depends on the shared `handle_testcases` lambda near the end of the file, not on any code inside this chunk.

## Risks

- The data is mechanically dense and easy to corrupt. A single missing digit, duplicated digit, or misplaced quote in an expected string can either break compilation or create a false test failure.
- Boundary risk is high at the end of the chunk because line 41759 is only the first string-fragment line for the `0x1.fffffffffffffp-965` case. Correctness of that row cannot be established without the following chunk.
- The array transition at lines 41040-41042 is semantically important. Moving rows across it would change which `handle_testcases` call covers them, even though both arrays are handled by the same harness.
- These rows stress very long fixed-format output. Implementations with off-by-one buffer accounting, incorrect precision handling, or slow decimal generation for extreme exponents are likely to fail here.
- Because expected strings are used to size stack buffers as `char buffer[correct_len]`, unusually long rows also exercise compiler support for variable-length arrays as accepted in this testsuite context.

## Unresolved Cross-Chunk References

- The declaration and earlier rows of `double_fixed_precision_to_chars_test_cases_3[]` are before this chunk, starting at line 30257.
- The first visible row is part of the "Ryu Printf d2fixed_test.cc D2fixedTest AllBinaryExponents" group, but the group comment and lower-exponent rows are before this chunk.
- The `0x1.fffffffffffffp-965` row starts at line 41757 and continues after line 41759; its complete expected string is outside this chunk.
- The remaining rows and closing brace of `double_fixed_precision_to_chars_test_cases_4[]` continue far beyond this range, up to just before `double_general_precision_to_chars_test_cases[]` at line 51841.
- The test harness that consumes these arrays is outside the chunk near lines 56984-57021.
