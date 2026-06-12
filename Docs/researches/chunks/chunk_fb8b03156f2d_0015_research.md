# Chunk Research: chunk_fb8b03156f2d_0015

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 44462-47381

## Scope

This chunk is a middle slice of the oversized libstdc++ testsuite source for `std::to_chars` on `double`. It sits inside the `inline constexpr double_to_chars_testcase double_fixed_precision_to_chars_test_cases_4[]` initializer, which begins earlier at line 41042 and is consumed later by `test01()`. The visible content is almost entirely table data: fixed-format, precision-specified expected outputs for hexadecimal floating literals of the form `0x1.fffffffffffffp-N`.

The requested boundaries cut through table entries. Line 44462 is the final string fragment and closing brace for the preceding `0x1.fffffffffffffp-719` test case, and line 47381 is inside the expected string for the `0x1.fffffffffffffp-358` case. Complete visible entries begin at `0x1.fffffffffffffp-718` with precision `770` and run through `0x1.fffffffffffffp-359` with precision `411`; the `-358` entry starts but is incomplete within this chunk. Counting the visible entry starts gives 361 case starts, but two boundary cases require adjacent chunks for their full records.

## APIs And Data Structures

The chunk contributes initializer elements to `double_fixed_precision_to_chars_test_cases_4[]`, using the file-level `double_to_chars_testcase` struct. Each complete element follows the four-argument constructor shape:

```c++
{double value, chars_format::fixed, int precision, const char* correct}
```

The API surface under test is not called directly in this chunk. These records are later passed by `test01()` into a lambda that calls either `std::to_chars(first, last, value, fmt, precision)` or the overload without precision depending on whether `precision` is present. Every entry in this chunk has `chars_format::fixed` and an explicit precision, so it targets the precision overload.

The `correct` field is represented as adjacent C++ string literals. This avoids very long physical lines while still producing one compile-time `const char*` string after literal concatenation. The expected strings are fixed decimal renderings beginning with `"0."` and a large number of leading zeroes, followed by the exact decimal expansion rounded/padded to the requested fixed precision.

## Control Flow

There is no executable control flow inside the chunk itself. The control flow dependency is external:

1. Static initialization creates the constexpr array entries at compile time.
2. `test01()` later calls `handle_testcases(double_fixed_precision_to_chars_test_cases_4)`.
3. `handle_testcases` iterates over every record, computes `correct_len = strlen(correct)`, and prepares a buffer exactly that size.
4. For precision-bearing records like these, it calls `to_chars(buffer, buffer + correct_len, value, fmt, *precision)`.
5. It verifies successful conversion, exact pointer advancement, and byte-for-byte equality with `correct`.
6. It repeats the conversion with a one-byte-short buffer and expects `errc::value_too_large` with the result pointer at the supplied end pointer.

This chunk therefore exercises the same two-path validation as the rest of the table: successful exact formatting and correct too-small-buffer failure.

## State And Test Coverage Signals

The state encoded here is a dense sweep over values close to the largest significand below `2.0`, scaled by negative binary exponents. The pattern is monotonic:

- Values are `0x1.fffffffffffffp-718` through at least `0x1.fffffffffffffp-359` in the complete visible range.
- The requested fixed precision decreases by one as the binary exponent increases by one: for example `-718` uses precision `770`, `-717` uses `769`, and `-359` uses `411`.
- Expected outputs remain less than one, so every full output starts with `0.` and uses many leading zeroes before the significant decimal digits.
- The decimal tails commonly end in powers-of-two-derived fractional suffixes such as long runs ending in `...546875`, reflecting exact binary-to-decimal fixed formatting of representable doubles.

This data stresses fixed-format formatting for very small normal or near-subnormal decimal magnitudes, especially long fractional outputs, leading zero handling, exact rounding, output length computation, and the relationship between precision and the number of emitted fractional digits.

## Dependencies

Visible dependencies are inherited from the file:

- `<charconv>` provides `std::to_chars`, `std::to_chars_result`, `std::chars_format`, and `std::errc` integration.
- `<cstring>` provides `strlen`, `memset`, and `memcmp` used by the downstream harness.
- `<optional>` supports `double_to_chars_testcase::precision`.
- `<limits>` and `<cfloat>` support other parts of the file; this chunk does not directly depend on their symbols.
- `<testsuite_hooks.h>` provides `VERIFY` used by `test01()`.
- The exact behavior depends on libstdc++'s floating `to_chars` implementation and on the compiler parsing the hexadecimal floating literals as IEEE binary64 `double` constants.

No helper functions, macros, or local mutable state are declared in this chunk.

## Risks

The main risk is data integrity rather than algorithmic control flow. A single changed digit, omitted literal segment, wrong precision, or misplaced comma would either produce a compile error or cause a strict `memcmp` failure later in `test01()`. Because the expected strings are hundreds of characters long, review and merge conflicts are error-prone.

The line-range boundaries are also risky for chunk-based research: this chunk starts after the beginning of one case and ends before completing another. Any merged per-file report must avoid treating those boundary fragments as independent complete cases.

The table depends on exact decimal expectations for binary64 values. Port assumptions are mostly handled elsewhere in the file, but this visible subrange has no local `#if` guard. A target whose `double` format or `to_chars` conformance diverges from the assumed IEEE behavior would fail these cases.

These tests allocate `char buffer[correct_len]` in the downstream harness. This chunk contributes very long `correct` strings, so the harness relies on compiler support for variable length arrays or a testsuite dialect/configuration that accepts them. The strings here are large but still bounded test literals.

## Unresolved Cross-Chunk References

- The array declaration for `double_fixed_precision_to_chars_test_cases_4[]` is outside this chunk at line 41042, so the chunk cannot independently name the enclosing initializer without prior context.
- The first visible line belongs to the previous chunk's `0x1.fffffffffffffp-719` case; its value, format, precision, and opening string fragments are not visible here.
- The `0x1.fffffffffffffp-358` case starts at line 47379 but its expected string continues past line 47381, so its full expected output and closing brace are in the next chunk.
- The `double_to_chars_testcase` type and constructors are declared near the top of the file, outside this chunk.
- The `test01()` harness and `main()` invocation are near the end of the file, outside this chunk, but they define how these table entries become executable assertions.
