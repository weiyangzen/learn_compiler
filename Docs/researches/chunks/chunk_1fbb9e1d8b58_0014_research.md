# Chunk Research: chunk_1fbb9e1d8b58_0014

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 41760-44461

## Scope

This chunk is a middle segment of the `inline constexpr double_to_chars_testcase double_fixed_precision_to_chars_test_cases_4[]` initializer. The table starts earlier at line 41042 and is later consumed by `test01()` through `handle_testcases(double_fixed_precision_to_chars_test_cases_4)`.

The requested range begins inside the expected-output string for the `0x1.fffffffffffffp-965` case and ends inside the expected-output string for the `0x1.fffffffffffffp-719` case. Fully visible records cover `0x1.fffffffffffffp-964` through `0x1.fffffffffffffp-720`; the chunk also contains the tail of `-965` and the head of `-719`.

## APIs And Data Shape

The visible code uses the `double_to_chars_testcase` aggregate-like class defined near the top of the file:

- `double value`
- `chars_format fmt`
- `optional<int> precision`
- `const char* correct`

Every visible record uses the constructor form:

```c++
{0x1.fffffffffffffp-EXP, chars_format::fixed, PRECISION, "0." "..."}
```

The API under test is `std::to_chars` for `double`, fixed format, with an explicit precision. The expected output strings are exact decimal fixed-format renderings of maximum-normalized-mantissa binary floating-point values. In this chunk the exponent increases from around `-965` to `-719`, while the fixed precision decreases accordingly from `1017` at the chunk entry boundary down to `771` for the `-719` entry start.

The data relies on C++ string-literal concatenation: each `correct` field is split across many adjacent quoted literals. The apparent long decimal strings are one compile-time `const char*` literal per testcase.

## Control Flow

There is no executable control flow inside this chunk. It is compile-time testcase data.

The relevant later control flow is outside the chunk:

1. `main()` calls `test01()`.
2. `test01()` defines `handle_testcases`.
3. `handle_testcases` iterates each testcase with structured binding.
4. For records with `precision` set, it calls:

```c++
to_chars(buffer, buffer + correct_len, value, fmt, *precision)
```

5. It verifies success, exact pointer advancement, and exact byte equality with `correct`.
6. It repeats the conversion with a buffer shortened by one byte and verifies `errc::value_too_large`.

For this chunk, every complete visible testcase has `precision`, so the precision-taking overload is the expected path.

## State And Invariants

The table is immutable program state because it is declared `inline constexpr`. This chunk contributes many static records to the fixed-precision test suite and does not mutate runtime state.

Important invariants visible in the data:

- `fmt` is always `chars_format::fixed`.
- `value` is always `0x1.fffffffffffffp-N` for the visible constructor starts.
- Expected strings always begin with `"0."` for complete visible entries because all values are positive and less than one.
- Precision decreases by one as the binary exponent increases by one. For example, `-964` uses precision `1016`, `-963` uses `1015`, and this pattern continues through `-720` using `772`.
- The decimal payload roughly doubles between adjacent exponent entries after leading zero alignment, matching powers of two with maximum mantissa.
- The expected strings intentionally contain hundreds of leading fractional zeroes and exact trailing decimal digits; these are not abbreviated at runtime.

## Dependencies

Direct dependencies for interpreting this chunk:

- `<charconv>` supplies `std::to_chars`, `std::to_chars_result`, and `std::chars_format`.
- `<optional>` backs the testcase `precision` field.
- `<cstring>` is used later for `strlen`, `memset`, and `memcmp` in the harness.
- `<testsuite_hooks.h>` supplies `VERIFY`.
- The file requires C++17, IEEE floating-point support, and a target with at least 32-bit size support via DejaGnu directives near the file top.

The decimal strings appear to be generated oracle values imported from the MSVC STL/Ryu-related tests mentioned in the file header and comments. This chunk depends on the surrounding initializer syntax before and after the requested range for valid C++ parsing.

## Risks

- The chunk boundaries split string literals/testcase records. Reviewing this range alone cannot validate the complete `-965` or `-719` expected strings.
- A single digit, missing quote, missing comma, or misplaced adjacent string literal would silently change the expected oracle or break compilation.
- These are very large fixed-format outputs. The test stresses buffer sizing, exact decimal generation, and `value_too_large` behavior, but it also increases compile-time source size and makes manual review error-prone.
- Because expected strings are literal oracles, any generator bug used to create them could be copied into the test data. The harness verifies libstdc++ against these literals, not against an independent runtime computation.
- The precision-taking overload is selected by `optional<int>` truthiness. If a record accidentally omitted precision in another chunk, it would use the non-precision overload and test different semantics.

## Unresolved Cross-Chunk References

- The declaration and opening records of `double_fixed_precision_to_chars_test_cases_4[]` are before this chunk, including the explanatory comment that this table tests maximum mantissas.
- The full `0x1.fffffffffffffp-965` record starts before line 41760.
- The full `0x1.fffffffffffffp-719` record finishes after line 44461.
- The remaining entries of `double_fixed_precision_to_chars_test_cases_4[]` continue after this chunk.
- The test harness that consumes this table is outside the chunk near the end of the file.
