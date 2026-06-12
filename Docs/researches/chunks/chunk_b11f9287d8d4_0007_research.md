# Chunk Research: chunk_b11f9287d8d4_0007

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 19771-23127

## Scope

This chunk is a contiguous middle slice of the C++17 libstdc++ `std::to_chars` double tests. It is data-only test input inside `inline constexpr double_to_chars_testcase double_scientific_precision_to_chars_test_cases_4[]`, whose declaration begins earlier at line 16476 and continues after this chunk. The rows in this chunk cover precision-specified `chars_format::scientific` conversions for the binary64 value family `0x1.fffffffffffffp<N>`, the largest significand below the next power of two, across exponents from `-637` through `+152`.

## APIs And Data Contracts

- The visible API surface is the `double_to_chars_testcase` aggregate-like struct used throughout the file. Each visible row uses the constructor shape `{double value, chars_format fmt, int precision, const char* correct}`.
- Every row sets `fmt` to `chars_format::scientific`, so the eventual tested overload is `std::to_chars(char*, char*, double, chars_format, int)`.
- The `precision` field is explicit for every row and represents the number of digits after the decimal point in scientific formatting. In this chunk it generally decreases as the binary exponent increases because fewer fractional decimal digits are required to print the exact decimal value at this precision regime.
- The `correct` field is a decimal scientific string literal, often split across adjacent string literals for readability. C++ literal concatenation makes each multi-line expected value one `const char*` string.
- The first visible row is:
  - value `0x1.fffffffffffffp-637`
  - format `chars_format::scientific`
  - precision `497`
  - expected exponent suffix `e-192`
- The last visible row is:
  - value `0x1.fffffffffffffp+152`
  - format `chars_format::scientific`
  - precision `46`
  - expected string `1.1417981541647677780815687527366559594358767616e+46`

## Control Flow

No executable control flow is defined inside this chunk. The chunk contributes entries to a global `inline constexpr` array. The file-level consumer, visible later in `test01()`, passes `double_scientific_precision_to_chars_test_cases_4` to `handle_testcases`.

For each row, `handle_testcases`:

1. Computes `correct_len = strlen(correct)`.
2. Creates a stack buffer of exactly `correct_len` bytes and clears it.
3. Calls the precision overload because `precision` is present.
4. Verifies `result.ec == errc{}`.
5. Verifies `result.ptr - buffer == correct_len`.
6. Verifies the emitted bytes match `correct` with `memcmp`.
7. Calls `to_chars` again with a buffer one byte too short.
8. Verifies `errc::value_too_large` and that `ptr` equals the supplied short end pointer.

The chunk therefore indirectly tests both exact scientific formatting and the no-partial-write success/failure boundary for each expected output length.

## State And Invariants

- State is immutable compile-time data. There are no assignments, mutation, loops, functions, or local variables in the requested range.
- The rows are ordered by increasing binary exponent for the fixed significand `0x1.fffffffffffffp`.
- Adjacent rows generally double the numeric value. This causes predictable decimal mantissa/exponent transitions, for example the leading decimal digit cycles from roughly `1.x` through `9.x` before the decimal exponent increments.
- Expected strings preserve exact decimal spellings for precision-specified output, including very long mantissas for negative binary exponents and compact strings for positive exponents.
- Exponent suffix formatting uses signs and at least two exponent digits where required by `to_chars` scientific formatting, for example `e-192`, `e-09`, and `e+46`.
- The row count in this chunk is high enough that compile-time object size, source size, and test runtime are material concerns, but each individual row has the same simple schema.

## Dependencies

- Depends on earlier file definitions:
  - `#include <charconv>` for `std::to_chars`, `std::to_chars_result`, `std::chars_format`, and `std::errc`.
  - `#include <optional>` for the `precision` field in `double_to_chars_testcase`.
  - `double_to_chars_testcase` constructors, defined near the top of the file.
  - The enclosing array `double_scientific_precision_to_chars_test_cases_4[]`, opened before this chunk.
- Depends on later file code:
  - `test01()` and its `handle_testcases` lambda consume this array.
  - `VERIFY` from `<testsuite_hooks.h>` enforces test assertions.
- Depends on C++17 and the GCC testsuite directives at the top of the file:
  - `dg-do run { target c++17 }`
  - `dg-require-effective-target ieee_floats`
  - `dg-require-effective-target size32plus`
- Depends on compiler support for hexadecimal floating literals such as `0x1.fffffffffffffp-637`.

## Risks And Edge Cases

- The chunk stresses very long precision formatting for subnormal-scale and tiny normal-scale decimal outputs. A one-digit mismatch in a long expected literal will fail exact `memcmp` comparison.
- The string literals are manually split across many physical lines. Missing quotes, missing concatenation boundaries, or accidental digit edits would still compile in some cases but alter the expected output.
- The stack buffer in the consumer is sized from `strlen(correct)`, so the longest rows here directly affect per-iteration stack allocation. The file requires `size32plus`, which reduces risk on targets with very small address spaces.
- The value family `0x1.fffffffffffffp<N>` lies immediately below powers of two. These cases are sensitive to conversion algorithms' rounding, carry propagation, decimal exponent selection, and precision handling.
- Because `precision` is supplied, these are not shortest-round-trip tests. They verify exact precision-controlled scientific output, so implementation changes that are correct for shortest formatting can still regress these rows.
- Positive-exponent rows near the end are shorter but test integer-like exact powers just below `2^(N+1)`, where decimal formatting can expose carry and large-integer digit-generation issues.

## Unresolved Cross-Chunk References

- The beginning of `double_scientific_precision_to_chars_test_cases_4[]` is outside this chunk. Earlier chunks define the array declaration and earlier entries for the same `0x1.fffffffffffffp<N>` scientific-precision sequence.
- This chunk starts mid-sequence at line 19771. The immediately preceding rows for exponents `-649` through `-638` are outside the requested range and are needed to verify full continuity from the array start.
- This chunk ends at exponent `+152`, but the array continues after line 23127 with `+153` and higher exponent rows. Later chunks are needed to understand the rest of the sequence and the array terminator.
- The consumer loop and `main()` are outside this chunk. This report infers runtime behavior from later file context, not from code inside the requested line range itself.
