# Chunk Research: chunk_2cbe336b8d98_0018

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 54405-57028

## Scope and Role

This chunk is the tail of the libstdc++ `std::to_chars` double-formatting run test. It begins inside the already-open `double_general_precision_to_chars_test_cases` array, completes that array, defines the complete `double_hex_precision_to_chars_test_cases` array, and contains the only execution harness in the file: `test01()` plus `main()`.

The visible data primarily verifies precision overload behavior for `chars_format::general` and `chars_format::hex`. The general-format portion concentrates on very large finite doubles near decimal powers and near `numeric_limits<double>::max()`, using long expected strings to exercise fixed-versus-scientific notation selection, exponent transitions, and rounding. The hex-format portion covers special values, boundary IEEE values, exponent formatting, precision handling, carry propagation, round-to-even behavior, and leading-hexit rounding.

## Visible APIs and Entry Points

- `double_general_precision_to_chars_test_cases` is completed in this range at line 56872. The array declaration starts before this chunk, so the chunk-local lines are only the final segment of the initializer.
- `double_hex_precision_to_chars_test_cases` is fully defined at lines 56874-56978 as an `inline constexpr double_to_chars_testcase[]`.
- `test01()` at lines 56980-57022 is the test driver for every testcase array in the file, including arrays defined in earlier chunks and the arrays finished or defined here.
- `main()` at lines 57024-57028 calls `test01()` and returns implicitly.
- The harness directly uses the C++17 `<charconv>` APIs `std::to_chars(char*, char*, double, chars_format)` and `std::to_chars(char*, char*, double, chars_format, int)`.
- The harness validates `std::to_chars_result::ec`, `std::to_chars_result::ptr`, successful `errc{}`, and failure `errc::value_too_large`.
- The harness uses `VERIFY` from `<testsuite_hooks.h>` for assertions and uses `strlen`, `memset`, and `memcmp` from `<cstring>`.

## Test Data Covered

- Lines 54405-56872 contain 809 visible `chars_format::general` testcase initializers, continuing a table that began before this chunk.
- The initial visible general cases are paired adjacent hexadecimal literals around powers of ten, such as `0x1.51b3a2a6b9c76p+757` and `0x1.51b3a2a6b9c77p+757`, with precision values from 228 upward. These pairs test whether rounding and notation selection cross from long fixed decimal output to normalized scientific output.
- The later general cases reach precision 309 and exponents near `+1023`, including `0x1.fffffffffffffp+1023`, the maximum finite double.
- Lines 56850-56871 add a targeted UCRT-related rounding regression value, `0x1.88e2d605edc3dp+345`, checked at precision 105 and then descending precisions 19 through 1.
- Lines 56874-56978 contain 84 visible `chars_format::hex` testcase initializers.
- Hex special-value cases cover positive and negative zero, infinity, NaN, and a normal signed value with precision 4.
- Hex corner cases cover min subnormal, max subnormal, min normal, max normal, and a representative ordinary value with 13 hex digits after the point.
- Hex exponent cases verify exponent text for negative, zero, and positive binary exponents, including multi-digit exponents such as `p-1009` and `p+1009`.
- Hex precision cases assert that negative precision requests full precision, zero precision omits the fractional point, and higher precision appends or preserves fractional hex digits.
- Hex rounding cases test every fractional hexit position, all combinations of least-significant bit, round bit, and trailing bits, carry propagation within the fraction, carry into the leading hexit, and rounding decisions when precision is zero.

## Control Flow

- `main()` calls `test01()`.
- `test01()` defines a generic lambda `handle_testcases` that accepts any testcase array by const reference.
- For each structured binding `[value, fmt, precision, correct]`, the lambda computes `correct_len = strlen(correct)`.
- It allocates an automatic `char buffer[correct_len]` and fills it with NUL bytes.
- It calls the precision overload of `to_chars` when `precision` contains a value, otherwise the non-precision overload.
- The success path verifies that `result.ec == errc{}`, that the returned pointer advanced exactly `correct_len` bytes, and that the buffer content exactly matches the expected byte string.
- The lambda then reuses the same buffer with an end pointer one byte too small, `buffer + correct_len - 1`.
- The too-small-buffer path verifies `errc::value_too_large` and confirms `result.ptr == buffer + correct_len - 1`.
- `test01()` invokes the lambda over all testcase arrays in a fixed order: baseline shortest tests, scientific precision arrays 1-4, fixed precision arrays 1-4, the general precision array completed in this chunk, and the hex precision array defined in this chunk.

## State and Data Dependencies

- The testcase record type `double_to_chars_testcase` is defined earlier in the file. It stores `double value`, `chars_format fmt`, `optional<int> precision`, and `const char* correct`.
- `double_inf` and `double_nan` are earlier `inline constexpr` constants used by the hex table in this chunk.
- The visible arrays are `inline constexpr`, so the source primarily contributes static test data rather than mutable runtime state.
- The only mutable runtime state in this chunk is local to `test01()`: `correct_len`, the automatic output buffer, and the two `to_chars_result` values per testcase.
- The output buffer intentionally has no extra terminator space and is compared with `memcmp`, matching `to_chars` semantics: `to_chars` writes characters but does not NUL-terminate.
- `precision` is an `optional<int>`; because every testcase in this chunk provides an explicit precision, all visible chunk-local table entries exercise the precision overload. The lambda still supports non-precision cases from earlier arrays.

## Dependencies

- Language/runtime requirements come from the file-level DejaGnu directives outside this chunk: C++17, IEEE floating-point, and `size32plus`.
- `<charconv>` supplies `std::to_chars`, `std::to_chars_result`, `std::chars_format`, and `std::errc`.
- `<optional>` supplies `std::optional<int>` in the testcase structure defined earlier.
- `<cstring>` supplies `strlen`, `memset`, and `memcmp`.
- `<limits>` supplies the earlier infinity and NaN constants used by the visible hex table.
- `<testsuite_hooks.h>` supplies `VERIFY`.
- Correctness depends on the implementation under test following the C++ `to_chars` formatting rules for double, including general-format precision selection, hexfloat precision semantics, IEEE special-value spelling, rounding, and buffer-exhaustion behavior.

## Risks and Invariants

- The chunk starts mid-array. Any isolated edit or extraction must preserve the opening declaration from the previous chunk and the closing brace at line 56872.
- Expected decimal strings are extremely long and adjacent cases often differ by only a few digits. Manual edits have high risk of introducing silent expectation corruption.
- The `char buffer[correct_len]` automatic array is a GCC extension if interpreted strictly as C++, because `correct_len` is not a constant expression. This is acceptable in the GCC testsuite context but is a portability constraint.
- The too-small-buffer test uses `buffer + correct_len - 1`. The visible expected strings are non-empty, so the pointer remains within the allocated buffer. Empty expected strings would make this harness invalid.
- The harness assumes `to_chars` leaves the returned pointer at the end pointer on `value_too_large`. A conforming or implementation-specific change in failure pointer behavior would break many tests at once.
- Since `to_chars` does not NUL-terminate, the `memset` is only defensive initialization; the actual validation relies on exact byte count and `memcmp`.
- Negative precision has special intended behavior in this imported test data: for general format earlier comments say it maps to `P == 6`, while in the visible hex table it requests full precision. Implementations must preserve those format-specific semantics expected by these tests.
- Hex zero-precision cases exercise subtle rounding of subnormal leading hexits and normal leading hexits. These are compact but high-value cases because they can expose mistakes in treating the implicit leading bit and tie-breaking.

## Unresolved Cross-Chunk References

- The declaration and earlier content of `double_general_precision_to_chars_test_cases` are outside this chunk, starting at line 51841. This chunk only completes that array.
- Earlier chunks define `double_to_chars_testcase`, `double_inf`, `double_nan`, and all includes and `using namespace std;`.
- `test01()` invokes `double_to_chars_test_cases`, `double_scientific_precision_to_chars_test_cases_1` through `_4`, and `double_fixed_precision_to_chars_test_cases_1` through `_4`, all defined before this chunk.
- The generated or imported origin of the long expected decimal strings is not visible here; this chunk records expectations but does not include the generator or derivation method.
- The actual `std::to_chars` implementation being tested is outside the testsuite file, in libstdc++ library sources.
