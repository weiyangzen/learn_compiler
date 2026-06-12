# Chunk Research: chunk_96f8280b5d82_0006

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`

Line range: 16917-19770

## Scope

This chunk is a middle slice of the oversized `double.cc` libstdc++ testsuite source. It sits inside the file-scope `inline constexpr double_to_chars_testcase double_scientific_precision_to_chars_test_cases_4[]` initializer, which starts earlier at line 16476. The local content is almost entirely table data: long expected output strings for `std::to_chars` formatting of `double` values in `chars_format::scientific` with explicit precision.

The line range begins inside the final string fragment of the preceding `0x1.fffffffffffffp-980` testcase. The first complete testcase visible in this chunk starts at line 16918 for `0x1.fffffffffffffp-979`. The range ends cleanly at line 19770 with the full expected string for `0x1.fffffffffffffp-638`; the next testcase, `0x1.fffffffffffffp-637`, begins just after this chunk.

## APIs And Data Model

The only API-facing type used in this chunk is `double_to_chars_testcase`, defined earlier in the file with fields:

- `double value`
- `chars_format fmt`
- `optional<int> precision`
- `const char* correct`

Each local initializer uses the constructor form:

```cpp
{0x1.fffffffffffffp-EXP, chars_format::scientific, PRECISION, "EXPECTED"}
```

For these rows, `precision` is always present and `fmt` is always `chars_format::scientific`. The expected strings are represented by adjacent C++ string literals, allowing the compiler to concatenate very long decimal strings at compile time.

The complete testcases in this chunk cover maximum finite significand values with binary exponents from `-979` through `-638`, inclusive. Their requested scientific precisions decrease from `736` at `p-979` to `498` at `p-638`. The expected decimal exponents visible in the output strings progress from about `e-295` through `e-192`.

## Control Flow

There is no executable control flow defined in this chunk. The control flow is provided elsewhere by `test01()`, which calls a local `handle_testcases` lambda for `double_scientific_precision_to_chars_test_cases_4`.

At runtime, each row from this array is consumed as follows:

- Calculate `correct_len` with `strlen(correct)`.
- Allocate a stack buffer sized to the expected output length.
- Call `std::to_chars(buffer, buffer + correct_len, value, fmt, *precision)`.
- Verify successful conversion, exact pointer advancement, and byte-for-byte equality with `correct`.
- Call `std::to_chars` again with one byte less space.
- Verify `errc::value_too_large` and that the returned pointer equals the too-small buffer end.

This means every row in this chunk validates both the successful formatting path and the output-buffer-too-small path for explicit-precision scientific conversion.

## State

The chunk contributes immutable compile-time state only. The array is `inline constexpr`, so it is intended to be defined in the test translation unit without mutable storage or initialization-time side effects.

The semantic state encoded by the rows is a dense sequence of boundary-oriented floating-point fixtures:

- The value always uses the maximum normal significand spelling `0x1.fffffffffffffp-N`.
- The binary exponent advances upward by one per complete row.
- Precision and expected decimal string length generally decrease as the exponent approaches zero.
- Expected decimal strings end with a scientific exponent suffix such as `e-295`, `e-294`, or `e-192`.

No local variables, dynamic allocations, global counters, environment state, or external resources are introduced by this chunk.

## Dependencies

Direct local dependencies visible from the chunk:

- `chars_format::scientific`, from `<charconv>` and `std`.
- Hexadecimal floating-point literals accepted by the C++ compiler.
- Adjacent string-literal concatenation for the long expected output strings.
- The earlier `double_to_chars_testcase` struct and its precision-taking constructor.

Cross-file or test-harness dependencies used when these rows execute:

- `std::to_chars` for floating-point conversion.
- `std::to_chars_result` and `std::errc`.
- `strlen`, `memcmp`, and `memset` from C string utilities.
- `VERIFY` from `testsuite_hooks.h`.
- The surrounding libstdc++ testsuite build mode, which must compile these very large constexpr arrays and run the generated executable.

## Risks

The main risk is fixture integrity. These expected strings are very long and manually embedded across many adjacent string literals, so a one-character typo, missing quote, missing digit, or misplaced exponent suffix would produce a precise but hard-to-audit test failure.

The range boundary is also risky for chunked research or mechanical editing. Line 16917 is not a standalone testcase; it belongs to the `p-980` row started in the previous chunk. A merge process that assumes every chunk starts on an initializer boundary could double-count or misattribute that testcase.

The tests are intentionally memory-sensitive in the harness. The success buffer is exactly `correct_len` bytes, with no spare byte for a null terminator, so the expected string length and `to_chars` pointer arithmetic must match exactly. Very long precision values also exercise large-output paths in the implementation.

Compiler and library behavior around exact rounding is central. The fixtures appear designed for the maximum mantissa, described earlier in the array as generating the most digits for each exponent. Any implementation change in floating-point formatting, rounding, or exponent formatting can break these rows.

## Unresolved Cross-Chunk References

- The array declaration and explanatory comment for `double_scientific_precision_to_chars_test_cases_4` are before this chunk, at lines 16476-16477.
- The `0x1.fffffffffffffp-980` testcase starts before this chunk and only its final string line appears at line 16917.
- The contiguous sequence continues after this chunk with `0x1.fffffffffffffp-637` at line 19771.
- The `double_to_chars_testcase` type, includes, namespace usage, and special value constants are defined near the top of the file.
- The runtime harness that consumes this array is near the end of the file; it invokes `handle_testcases(double_scientific_precision_to_chars_test_cases_4)`.
