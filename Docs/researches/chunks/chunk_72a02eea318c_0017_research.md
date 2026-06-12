# Chunk Research: chunk_72a02eea318c_0017

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 50810-54404

## Scope

This chunk is a data-only slice of the libstdc++ C++17 `std::to_chars` double tests. It begins inside the final string literal fragment for the `{0x1.fffffffffffffp+766, chars_format::fixed, 0, ...}` testcase, then contains the remainder of `double_fixed_precision_to_chars_test_cases_4[]` through its closing brace at line 51839. It then enters `double_general_precision_to_chars_test_cases[]` at line 51841 and continues through the complete `{0x1.0e294eebc7d2cp+754, chars_format::general, 227, ...}` testcase.

The fixed-format portion continues the table that tests maximum mantissas. Complete visible fixed records run from `0x1.fffffffffffffp+767` through `0x1.fffffffffffffp+1023`, all with `chars_format::fixed` and precision `0`. The general-format portion starts with special values and broad precision/notation tests, then reaches generated transition cases for general formatting with precisions up to `227`.

## APIs And Data Shape

The visible records use the `double_to_chars_testcase` type declared earlier in the file:

- `double value`
- `chars_format fmt`
- `optional<int> precision`
- `const char* correct`

All complete visible records use the constructor form with an explicit precision:

```c++
{value, chars_format::fixed_or_general, precision, "expected"}
```

The tested library API is the precision-taking overload of `std::to_chars` for `double`:

```c++
to_chars(buffer, buffer + correct_len, value, fmt, *precision)
```

The chunk contributes 257 visible fixed-format initializer starts and 1,650 general-format initializer starts, including the four special `double_inf`/`double_nan` general cases. Expected outputs are adjacent C string literals, so each multi-line decimal oracle is one compile-time `const char*`.

## Control Flow

There is no executable control flow in this line range; it is constexpr testcase data. Runtime flow is supplied later by `test01()`:

1. `main()` calls `test01()`.
2. `test01()` calls `handle_testcases(double_fixed_precision_to_chars_test_cases_4)` and later `handle_testcases(double_general_precision_to_chars_test_cases)`.
3. The lambda iterates each testcase with structured binding.
4. Because these records have engaged `precision`, it calls the precision-taking `std::to_chars` overload.
5. It verifies `errc{}`, exact returned pointer advancement, and byte-for-byte equality with `correct`.
6. It repeats the conversion with a buffer one byte too small and verifies `errc::value_too_large` with the pointer at the short-buffer end.

For this chunk, the effective tested behavior is exact fixed-format integer output for enormous finite doubles, exact general-format notation selection and rounding, plus the too-small-buffer error path for both groups.

## State And Invariants

The arrays are `inline constexpr`, so this chunk only contributes immutable program state. There are no local variables, mutations, functions, or branches in the chunk itself.

Important visible invariants:

- The fixed-format tail uses `chars_format::fixed`, precision `0`, positive hexadecimal floating literals with maximum mantissa, and expected outputs without decimal points.
- The fixed values proceed monotonically by binary exponent from the previous chunk's `+766` boundary through maximum finite `0x1.fffffffffffffp+1023`.
- `double_fixed_precision_to_chars_test_cases_4[]` closes at line 51839; the next array is `double_general_precision_to_chars_test_cases[]`.
- The general-format table begins with zero, negative zero, infinities, NaNs, and ordinary signed values at precision `4`.
- General corner cases include min subnormal, max subnormal, min normal, max normal, maximum-length finite output, negative and zero precision semantics, trailing-zero trimming, fixed/scientific notation transitions, and rounding that can change the scientific exponent `X`.
- Later general records in this chunk are dense transition pairs around powers of ten and notation boundaries. Adjacent hexadecimal literals often differ by one least-significant bit and expect different fixed/scientific outputs.

## Dependencies

Direct dependencies are declared earlier in the file:

- `<charconv>` provides `std::to_chars`, `std::to_chars_result`, `std::chars_format`, and `std::errc`.
- `<optional>` provides the testcase `precision` field.
- `<cstring>` is used by the later harness for `strlen`, `memset`, and `memcmp`.
- `<limits>` provides `double_inf` and `double_nan`.
- `<testsuite_hooks.h>` provides `VERIFY`.

The file-level DejaGnu directives require C++17, IEEE floating-point support, and a size32plus target. The expected values come from the imported MSVC STL/Ryu-oriented testcase corpus noted in the file header and local comments.

## Risks And Edge Cases

- The start boundary is inside the `0x1.fffffffffffffp+766` fixed expected string. That testcase cannot be fully validated from this chunk alone.
- The chunk has an internal array boundary. Any report or tooling that assumes one chunk maps to one initializer will miss that lines 50810-51839 are fixed tests and 51841-54404 are general tests.
- The decimal oracle strings are extremely long. A single digit edit, missing literal fragment, or reordered fragment changes the exact `memcmp` expectation.
- Adjacent string-literal concatenation is intentional. Adding punctuation between fragments would break the expected output or the C++ syntax.
- Fixed precision `0` for very large values stresses integer decimal generation, buffer sizing, and maximum finite binary64 formatting.
- General precision tests are sensitive to C/C++ general-format rules: precision interpretation, trailing-zero trimming, decimal point removal, round-to-even behavior, and selection between fixed and scientific notation after trial scientific rounding.
- Several general cases rely on neighboring hexadecimal literals around transition thresholds; preserving the exact hex literal spelling is as important as preserving the decimal string.
- The verification buffer is exactly `correct_len` bytes and intentionally lacks a null terminator. This matches `to_chars`, but it makes expected lengths part of the oracle.

## Unresolved Cross-Chunk References

- The declaration and early records of `double_fixed_precision_to_chars_test_cases_4[]` are before this chunk, including the comment that explains the maximum-mantissa coverage.
- The full `0x1.fffffffffffffp+766` fixed testcase begins before line 50810.
- `double_general_precision_to_chars_test_cases[]` continues after line 54404 with further transition records and later high-precision cases.
- The `double_to_chars_testcase` struct, helper constants, includes, and DejaGnu directives are defined near the top of the file.
- The consuming `test01()` lambda and `main()` are near the end of the file, outside this chunk.
- Other testcase arrays in the same file cover no-precision, scientific precision, fixed precision, and hex precision behavior and are needed for a complete per-file interpretation.
