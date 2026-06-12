# Chunk Research: chunk_8ea67af51113_0001

Source path: `sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.msvc/double_general_precision_to_chars_test_cases.hpp`
Line range: 1-3705

## Scope

This chunk is the opening and majority slice of a libc++/MSVC-derived floating `to_chars` conformance data header. It opens the include guard, includes `<charconv>` and local `test.hpp`, imports `std`, documents the C11 `%g`/general-format precision rule, and begins the inline constexpr array `double_general_precision_to_chars_test_cases`.

The range is data-only C++: it defines no functions and contains no executable statements beyond static initialization of an array. Lines 21-3705 contain the start of `inline constexpr DoublePrecisionToCharsTestCase double_general_precision_to_chars_test_cases[]`, with 2,060 visible test-case initializers. Every visible case uses `chars_format::general` and provides a `double` input, an `int` precision, and the expected decimal character sequence.

The chunk is not a complete header by itself. It starts the include guard and the array, but the requested range ends at line 3705 in the middle of another test-case initializer; the string literal and remainder of the array are in later lines.

## APIs And Data Defined

- Public data symbol: `double_general_precision_to_chars_test_cases`, an `inline constexpr` array intended for direct inclusion by `test.cpp`.
- Element type: `DoublePrecisionToCharsTestCase` from `test.hpp`, with fields `double value`, `chars_format fmt`, `int precision`, and `const char* correct`.
- Constants and helper data referenced from `test.hpp`: `double_inf`, `double_nan`, and `double_nan_payload`.
- Standard API dependency in the data: `std::chars_format::general`, made unqualified by `using namespace std`.

Visible test families include:

- Special values and signs: positive/negative zero, infinities, quiet NaNs, payload NaNs, and an ordinary signed value.
- IEEE-754 edge values: minimum subnormal, maximum subnormal, minimum normal, maximum normal, and maximum-length general output at very large requested precision.
- Precision semantics: negative precision requests behave as effective precision `P == 6`; zero precision behaves as `P == 1`.
- Fixed-vs-scientific selection under the C11 `%g` rule: fixed is selected when `P > X >= -4`; otherwise scientific is selected with precision `P - 1`.
- General-format cleanup: trailing fractional zeros and a now-empty decimal point are removed in both fixed and scientific notation.
- Rounding behavior: many rows are annotated as round-to-even, exact, or exponent-changing corner cases.
- Transition grids: dense values around powers of ten and around the scientific exponent thresholds, including adjacent hexadecimal floating literals that differ by one representable double.
- Large precision stress data: precision `5000`, precision `25`, and precision `309` cases exercise implementation lookup tables and maximum decimal exponent behavior.

## Control Flow

There is no local runtime control flow. The effective flow is in the consumer:

1. `test.cpp` includes this header.
2. Its test driver iterates `for (const auto& t : double_general_precision_to_chars_test_cases)`.
3. Each row is passed to `test_floating_to_chars(t.value, t.fmt, t.precision, t.correct)`.
4. The shared helper invokes `std::to_chars(first, last, value, fmt, precision)` over many buffer sizes, checking both insufficient-buffer failure and successful exact output.

This table therefore drives control flow indirectly by choosing values that force the implementation through general-format notation selection, rounding, trimming, buffer sizing, and long-output code paths.

## State And Data Effects

- The chunk itself has no mutable state.
- The array is compile-time data with static storage due to `inline constexpr`.
- Consumer state affected during tests is limited to stack/local buffers, `to_chars_result`, and assertions in the test harness.
- Expected strings are part of the test oracle. Any change to a literal changes the accepted behavior for `std::to_chars` general precision.
- The long string literals are intentionally split across adjacent C++ string tokens; concatenation at compile time is required for the expected result.

## Dependencies

- `<charconv>` supplies `std::chars_format`.
- `test.hpp` supplies `DoublePrecisionToCharsTestCase` and floating special-value constants.
- `test.cpp` includes this header and performs the iteration over the array.
- The tested library API is `std::to_chars` for floating-point values with `(first, last, double, chars_format, int precision)`.
- The expected semantics are documented against C11 7.21.6.1 `fprintf` general conversion rules.
- Related data headers in the same directory cover float general precision and double fixed/scientific/hex precision; they share the same test harness contracts.

## Risks And Invariants

- Exact text matters. Expected outputs include exponent sign formatting such as `e-05`/`e+03`, no decimal point after trimming, and MSVC-compatible NaN spellings such as `-nan(ind)`.
- The notation-selection boundary depends on the rounded scientific exponent `X`, not just the unrounded input magnitude. Several cases around `999.9`, `99.999`, and `0.0000999999` exist specifically to catch this.
- Negative and zero precision are non-obvious cases: negative means default precision 6, while zero means effective precision 1.
- Round-to-even cases must remain exact; changing an adjacent hex literal or decimal string by one digit can invalidate the intended halfway/neighbor coverage.
- Large-precision rows stress table bounds and maximum output lengths. Shortening these literals or replacing hex literals with rounded decimal literals would weaken the test.
- This requested range is syntactically incomplete. A parser or checker limited to lines 1-3705 will see an unterminated array and a partially visible initializer at line 3705.
- `using namespace std` is part of the local style in these test headers; removing it would require qualifying every `chars_format` use.

## Unresolved Cross-Chunk References

- Lines after 3705 contain the remainder of the initializer started at line 3705, additional `double_general_precision_to_chars_test_cases` entries, the closing `};`, and the closing include guard.
- The actual definitions of `test_floating_to_chars` and buffer/assertion behavior are in `test.cpp`, outside this chunk.
- The struct and constants referenced from `test.hpp` are external to this source file.
- The generation source for the large transition table is not visible here; the chunk exposes the resulting oracle data but not how the adjacent hexadecimal literals and expected strings were produced.
- Later rows in this same file include additional regression cases mentioned by comments beyond this range, so this chunk should not be treated as the full behavioral inventory for double general-precision `to_chars`.
