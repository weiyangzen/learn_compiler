# Chunk Research: chunk_81a60725563e_0009

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 26875-29928

## Scope

This chunk is a middle slice of the oversized `double.cc` testsuite file. It contains fixed-format `double_to_chars_testcase` aggregate entries for `std::to_chars` with `chars_format::fixed` and explicit precision. The visible entries are part of `double_fixed_precision_to_chars_test_cases_2`, the all-powers-of-ten fixed precision table that begins before this chunk and ends after it.

The chunk starts inside the expected output string for the `1e-320` testcase and ends inside the expected output string for the `1e+227` testcase. Complete visible testcase coverage runs from `1e-319` through `1e+226`, with boundary fragments for `1e-320` and `1e+227`.

## APIs And Data Shape

- The chunk contributes only compile-time testcase data; it does not define functions, classes, or macros.
- Each complete entry has the shape `{ double value, chars_format::fixed, int precision, const char* correct }`.
- The entries rely on the earlier `double_to_chars_testcase` constructor that stores `value`, `fmt`, an engaged `optional<int> precision`, and the expected output string.
- `chars_format::fixed` is used for every entry in the chunk.
- Negative powers of ten use very large precision values, often in the hundreds or above 1000, to assert the exact fixed decimal expansion of tiny binary64 values.
- Positive powers of ten use precision `0`, meaning the expected fixed output has no fractional digits but still goes through the precision overload because the optional is engaged.
- Expected strings are represented as adjacent C++ string literals. The compiler concatenates these into one `const char*` per testcase.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is supplied later by `test01()`, which iterates over `double_fixed_precision_to_chars_test_cases_2` through `handle_testcases`.

For each testcase, the later harness:

- Computes `correct_len` with `strlen(correct)`.
- Allocates a stack buffer of exactly `correct_len` bytes.
- Calls `std::to_chars(buffer, buffer + correct_len, value, fmt, *precision)` when `precision` is engaged.
- Verifies success, exact pointer advancement, and byte-for-byte equality with `correct`.
- Repeats with one byte less capacity and verifies `errc::value_too_large`.

Because all entries in this chunk include an explicit precision argument, all of them should take the precision overload in the harness, including precision `0` cases.

## State And Invariants

- The data is static compile-time state in an `inline constexpr` testcase array.
- The visible sequence is monotonic in decimal exponent: tiny values increase from around `1e-319` toward `1e-1`, then `1e+0` upward through the visible positive exponent range.
- For negative exponents, expected strings begin with `"0."` followed by many leading zeroes and exact trailing digits for the binary64 value.
- Around `1e+0` through `1e+22`, many fixed outputs are exact decimal powers of ten. From roughly `1e+23` onward, expected outputs expose binary64 representation error and are not simple decimal powers.
- Precision values for negative powers generally match the number of significant fractional digits required by the fixed-format exact output. Positive powers use precision `0`.
- No null terminator is required in the test buffer; the harness compares exactly `correct_len` bytes.

## Dependencies

- Depends on declarations outside this chunk: `double_to_chars_testcase`, `std::chars_format`, `std::optional`, and the array declaration for `double_fixed_precision_to_chars_test_cases_2`.
- Depends on `<charconv>` behavior for `std::to_chars` fixed-format double conversion.
- Depends on the test harness and `VERIFY` macro from later code and libstdc++ testsuite support.
- The expected values appear to derive from Ryu printf fixed-format tests, as indicated by the array comments immediately before the chunk.

## Risks

- Boundary risk: this chunk begins and ends inside string literal/testcase entries, so chunk-local parsing cannot validate the first and last visible testcases without adjacent chunks.
- Exactness risk: the very long expected strings are manually embedded oracle data; a single digit, missing quote, or misplaced adjacent string literal would silently change the expected result or fail compilation.
- Harness risk: the later buffer is variable-length and exactly `correct_len`; these huge expected outputs create large stack allocations per iteration, though one testcase at a time.
- Semantic risk: precision `0` is meaningful and must remain an engaged optional. Any refactor that treats `0` as "no precision" would change the overload under test for all positive exponent entries in this chunk.
- Portability risk: these tests assume IEEE-754 binary64 `double` behavior and exact libstdc++ formatting semantics.
- Maintenance risk: generated-looking fixed expansions are difficult to review by eye, especially for subnormal and high-magnitude values.

## Unresolved Cross-Chunk References

- The array declaration and comment naming this as the Ryu `D2fixedTest AllPowersOfTen` set are before line 26875.
- The `1e-320` testcase starts before this chunk, so its full value/precision/header are not visible here.
- The `1e+227` testcase continues after line 29928, so its full expected output is not visible here.
- The `double_fixed_precision_to_chars_test_cases_2` array terminator is after this chunk at line 30255.
- The consuming harness, including overload selection and `VERIFY` checks, is much later around lines 56980-57017.
