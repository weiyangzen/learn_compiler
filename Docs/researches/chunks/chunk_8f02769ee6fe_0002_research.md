# Chunk Research: chunk_8f02769ee6fe_0002

Source path: `sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.msvc/double_fixed_precision_to_chars_test_cases_4.hpp`
Line range: 2687-5513

## Scope

This chunk is a middle slice of the `double_fixed_precision_to_chars_test_cases_4` constexpr table used by the libc++ MSVC-derived `<charconv>` tests. It contains fixed-format precision test vectors for binary64 values with the maximum normal mantissa spelling `0x1.fffffffffffffpN`, where `N` is a negative binary exponent. Each row supplies a `double`, `chars_format::fixed`, a decimal precision, and the exact expected decimal output string for `std::to_chars`.

The requested range starts inside the expected string for the row that begins at line 2683, `{0x1.fffffffffffffp-793, chars_format::fixed, 845, ...}`. It then contains complete rows from `0x1.fffffffffffffp-792` through `0x1.fffffffffffffp-480`, and ends after the first long zero string of the row beginning at line 5511, `{0x1.fffffffffffffp-479, chars_format::fixed, 531, ...}`. Because both boundaries cut through table entries, this chunk is not a standalone syntactic unit.

## APIs And Data Defined

- The surrounding header defines `inline constexpr DoublePrecisionToCharsTestCase double_fixed_precision_to_chars_test_cases_4[]`.
- The test-case type comes from `test.hpp` and has the fields `double value`, `chars_format fmt`, `int precision`, and `const char* correct`.
- All visible test entries use `chars_format::fixed`.
- The complete rows visible inside the requested range cover 313 exponent/precision pairs:
  - First complete row: `0x1.fffffffffffffp-792`, precision `844`, beginning at line 2693.
  - Last complete row: `0x1.fffffffffffffp-480`, precision `532`, ending at line 5510.
  - The precision decreases by one as the binary exponent increases by one, matching the expected fixed-decimal fractional digit count for these tiny positive doubles.
- Including split boundary rows, the range visibly references rows from `0x1.fffffffffffffp-793` through `0x1.fffffffffffffp-479`.
- Each expected output is encoded as adjacent C string literals. The compiler concatenates these into one `const char*` decimal representation beginning with `"0."` for each complete row.
- The strings are exact fixed-notation outputs with hundreds of leading fractional zeros followed by a long exact decimal expansion ending in binary-denominator artifacts such as trailing `...859375`, `...546875`, or related powers-of-two decimal tails.

This header itself exposes no functions, classes, templates, macros, or new includes in this range. Its public surface is data consumed by the test driver through the already-declared array.

## Control Flow

There is no executable control flow in this chunk. It is compile-time test data.

The consuming control flow is in `charconv.msvc/test.cpp`:

1. The test driver includes `double_fixed_precision_to_chars_test_cases_4.hpp`.
2. `all_floating_tests()` iterates `for (const auto& t : double_fixed_precision_to_chars_test_cases_4)`.
3. Each row is passed to `test_floating_to_chars(t.value, t.fmt, t.precision, t.correct)`.
4. `test_floating_to_chars()` delegates to `test_common_to_chars()`.
5. `test_common_to_chars()` calls `std::to_chars(first, last, value, fmt, precision)` for precision-bearing floating-point rows, compares the successful output against `correct`, and also checks too-small buffers for `errc::value_too_large`.

The table order is linear by increasing binary exponent. There is no branching in the data, but the selected values drive the test harness through the fixed-format floating-point `to_chars` overload with explicit precision.

## State And Data Effects

- The chunk has no mutable state and performs no I/O.
- It contributes static read-only test data to the test binary.
- At runtime, each visible row causes the test harness to allocate/fill a local buffer, call `std::to_chars`, and compare the returned pointer, error code, and output bytes.
- These cases stress the implementation's handling of very small positive normal doubles in fixed notation, especially long fractional outputs, leading zero runs, exact decimal generation, and buffer-boundary behavior.
- The harness buffer sizing for doubles allows the worst fixed-notation double length, so these rows are expected to fit when the output range is at least `correct.size()` and fail cleanly for shorter ranges.

## Dependencies

- `<charconv>` supplies `std::chars_format` in this header and `std::to_chars` in the consuming test.
- `test.hpp` supplies `DoublePrecisionToCharsTestCase` and imports standard names used by these test-case headers.
- `charconv.msvc/test.cpp` includes this header and owns the runtime validation logic.
- The correctness of the expected decimal strings depends on binary64 hexadecimal floating literals being interpreted exactly by the compiler.
- This file is one of four double fixed-precision case headers; the surrounding test suite also covers float fixed/scientific/general/hex cases and other double formats.

## Risks And Invariants

- Exact string fidelity is the central invariant. A single changed digit, missing adjacent string literal, or misplaced quote changes the required `to_chars` output.
- The numeric pattern is regular: for complete rows in this chunk, exponent `-792` maps to precision `844` and each following row increments the exponent and decrements precision by one through exponent `-480` and precision `532`.
- The values intentionally use the maximum binary64 significand at each exponent, which is called out near the top of the file as generating the most digits for each exponent. Replacing these with nearby literals would weaken coverage.
- Adjacent string literal concatenation is part of the representation. Formatting-only edits can still alter semantics if commas, braces, or literal boundaries are changed incorrectly.
- The requested range starts and ends inside table entries. Chunk-local parsers or validators must not treat line 2687 as the start of a row or line 5513 as a complete row.
- The expected outputs are extremely long; manual maintenance is error-prone and should be avoided unless regenerated or independently verified.
- Test runtime and object size can be affected by this table because it embeds many long string literals, but this is deliberate coverage for worst-case fixed-format conversion.

## Unresolved Cross-Chunk References

- Lines before 2687 contain the start of the `0x1.fffffffffffffp-793` row, including its value, format, precision, `"0."`, and leading zero string literals.
- Lines after 5513 contain the remainder of the `0x1.fffffffffffffp-479` expected string and subsequent rows down to the end of the table.
- The opening include guard, includes, namespace directive, table declaration, and top-of-file comment explaining the maximum-mantissa strategy are outside this requested range.
- The closing array brace and include-guard `#endif` are outside this chunk.
- Runtime assertions, buffer sizing, and actual `std::to_chars` invocation are in `charconv.msvc/test.cpp`, not in this data header.
