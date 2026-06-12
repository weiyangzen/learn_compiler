# Chunk Research: chunk_3dd920163e7e_0008

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`  
Line range: 23128-26874

## Scope

This chunk is a data-only slice of the C++17 `std::to_chars` double tests. It starts in the middle of `double_scientific_precision_to_chars_test_cases_4[]`, closes that table, defines the whole `double_fixed_precision_to_chars_test_cases_1[]` table, and starts `double_fixed_precision_to_chars_test_cases_2[]`.

No function bodies, loops, branches, or new type definitions are introduced inside the requested range. The executable behavior is supplied later by `test01()`, which iterates these arrays and compares `std::to_chars` output against each literal `correct` string.

## APIs And Data Contract

The visible tables use the file-local `double_to_chars_testcase` aggregate:

- `double value`
- `chars_format fmt`
- `optional<int> precision`
- `const char* correct`

Every visible initializer uses the precision-bearing constructor form `{value, fmt, precision, correct}`. The format is either `chars_format::scientific` or `chars_format::fixed`.

Visible data contributions:

- Lines 23128-26569 continue and close `double_scientific_precision_to_chars_test_cases_4[]`. This range tests `0x1.fffffffffffffp+153` through `0x1.fffffffffffffp+1023` with `chars_format::scientific`. The precision generally tracks the decimal exponent width needed to print the maximum significand with many exact digits, ending at the maximum finite double with precision `308`.
- Lines 26571-26820 define all of `double_fixed_precision_to_chars_test_cases_1[]`. This table covers fixed-format precision cases for zero, signed zero, infinities, NaNs, ordinary signed decimals, minimum/maximum finite and subnormal boundary values, ties-to-even, non-tie rounding, integer carry propagation, varying precision, negative precision fallback behavior, and a small regression case.
- Lines 26822-26874 begin `double_fixed_precision_to_chars_test_cases_2[]`. The visible portion starts the Ryu `D2fixedTest AllPowersOfTen` series and contains complete fixed-format cases for `1e-323`, `1e-322`, and `1e-321`, plus the first part of the `1e-320` case.

The correctness contract is positional and literal. The test harness later computes `strlen(correct)`, calls `to_chars` into a buffer of exactly that length, verifies success and exact byte equality, then retries with one fewer byte and expects `errc::value_too_large`.

## Control Flow

There is no local control flow in this chunk. Runtime control flow reaches this data from the later `test01()` function:

1. `main()` calls `test01()`.
2. `test01()` defines `handle_testcases`, a generic lambda over testcase arrays.
3. The lambda destructures each testcase into `value`, `fmt`, `precision`, and `correct`.
4. If `precision` is engaged, it calls `to_chars(buffer, buffer + correct_len, value, fmt, *precision)`; otherwise it calls the overload without precision.
5. It verifies successful conversion, exact pointer advancement, and `memcmp` equality with `correct`.
6. It repeats with a buffer that is one byte too small and verifies `errc::value_too_large`.
7. `test01()` calls the lambda on `double_scientific_precision_to_chars_test_cases_4`, `double_fixed_precision_to_chars_test_cases_1`, and `double_fixed_precision_to_chars_test_cases_2` among the other file-level tables.

For this chunk, all visible cases use an engaged precision, so the precision overload of `std::to_chars` is the relevant API path.

## State And Semantics

The chunk is immutable compile-time test state declared as `inline constexpr` arrays. It has no mutable runtime state of its own.

The scientific portion stresses exact formatting of the largest binary significand, `0x1.fffffffffffffp`, across high positive binary exponents. It verifies decimal digit generation, exponent formatting, long mantissa output, and the maximum finite double case.

The fixed table switches semantic focus from scientific exponent output to fixed decimal rounding. It covers:

- Special spellings: `0.0000`, `-0.0000`, `inf`, `-inf`, `nan`, and `-nan` under fixed format with precision.
- Boundary magnitude output: minimum subnormal at precision `1074`, maximum finite double at precision `0`, max subnormal, and min normal.
- Rounding mode expectations: halfway values such as `0.125`, `0.375`, `2.5`, `3.5`, `9.5`, and `10.5` show ties-to-even behavior.
- Non-halfway cases close to ties, including comments explaining why decimal values near `0.75` and `0.25` round away from the exact-tie result.
- Carry propagation across fractional and integer digits, such as `0.9999` to `1.000`, `9.99` to `10.0`, and `299.9` to `300`.
- Precision sweep for `1729.142857142857` from precision `47` down to `0`, plus negative precisions `-1`, `-2`, and `-3`, which the comments expect to request 6 digits after the decimal point.
- Very small fixed outputs that round to zero, including `0.004`, `0.4`, `0.5`, and `7.018232e-82`.

The opening of `double_fixed_precision_to_chars_test_cases_2[]` continues fixed-format stress testing with powers of ten at the lower end of the double range. These entries have very large precisions around `1071`-`1073` and long decimal strings beginning with `0.` followed by hundreds of zeros.

## Dependencies

Visible and cross-chunk dependencies include:

- `<charconv>` for `std::to_chars`, `std::to_chars_result`, `std::chars_format`, and `std::errc`.
- `<optional>` for the `optional<int>` precision field.
- `<cstring>` for `strlen`, `memset`, and `memcmp` in the harness.
- `<limits>` for `double_inf` and `double_nan`, both defined before this chunk and used in `double_fixed_precision_to_chars_test_cases_1[]`.
- `<testsuite_hooks.h>` for the `VERIFY` macro used by the harness.
- GCC test directives at the top of the file require C++17, IEEE floating point, and a size32plus target.
- The test data cites Ryu Printf test groups such as `d2fixed_test.cc D2fixedTest Basic`, `Zero`, `MinMax`, `RoundToEven`, `RoundToEvenInteger`, `NonRoundToEvenScenarios`, `VaryingPrecision`, `Carrying`, `RoundingResultZero`, `Regression`, and `AllPowersOfTen`.

## Risks And Edge Cases

- The chunk begins inside `double_scientific_precision_to_chars_test_cases_4[]`; its declaration and early cases are outside this range. The first visible initializer is not a standalone syntactic unit for the table.
- The chunk ends inside the string literal for the `1e-320` testcase in `double_fixed_precision_to_chars_test_cases_2[]`. Lines after 26874 are required to complete that logical initializer.
- The long expected strings are manually embedded as adjacent string literals. Any missing digit, extra digit, changed split, or mistaken exponent text changes the test oracle.
- Very large fixed precisions such as `1074` and long scientific precisions such as `308` make the tests sensitive to buffer sizing and compile-time string literal integrity.
- Negative precision cases rely on implementation/test semantics visible only through the surrounding harness and library under test; they are intentionally unusual for `to_chars` precision handling.
- Special values under fixed format deliberately ignore the numeric precision in their spelling (`inf`, `nan`). A formatter that applies precision logic before special-case handling would fail these entries.
- Signed zero is explicitly distinguished from positive zero in fixed output.

## Unresolved Cross-Chunk References

- The start of `double_scientific_precision_to_chars_test_cases_4[]` is before this chunk at line 16476, including its comment explaining that it tests the maximum mantissa.
- The preceding chunk contains the scientific cases up to `0x1.fffffffffffffp+152`; this chunk resumes at exponent `+153`.
- The `1e-320` fixed testcase started at line 26864 continues after line 26874, and the rest of `double_fixed_precision_to_chars_test_cases_2[]` continues into later chunks.
- The `double_to_chars_testcase` type, `double_inf`, and `double_nan` definitions are before this chunk.
- The consumer harness `test01()` and `main()` are much later in the file, around lines 56980-57028.
- The implementation under test, `std::to_chars` for `double`, is in libstdc++ library code outside this testcase file.
