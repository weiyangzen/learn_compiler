# Chunk Research: chunk_9cf515e380dc_0012

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`  
Line range: 35438-38768

## Scope

This chunk is a contiguous slice of the `inline constexpr double_to_chars_testcase double_fixed_precision_to_chars_test_cases_3[]` initializer. The owning array starts at line 30257 and is documented there as Ryu printf `d2fixed_test.cc` `D2fixedTest AllBinaryExponents`: it tests every binary exponent with randomly generated mantissas. The requested slice starts in the final string-fragment line of a prior testcase and then contains complete fixed-format precision testcases from about `0x1.2bc49fa39fb10p-518` through `0x1.37e20c15e4800p+375`.

## APIs And Data Structures

The visible records are `double_to_chars_testcase` aggregate/constructor initializers with four logical fields:

- `double value`: a C++ hexadecimal floating literal, covering very small negative binary exponents, crossing values below and above 1, and growing into very large positive exponents.
- `chars_format fmt`: always `chars_format::fixed` in this chunk.
- `optional<int> precision`: supplied as an integer precision argument. It decreases from the high hundreds for tiny magnitudes to `0` for large integral fixed outputs.
- `const char* correct`: the exact expected output from `std::to_chars` in fixed mode, represented as adjacent C string literals.

The only directly visible API dependency in the chunk is `std::chars_format::fixed`; the actual `std::to_chars` invocation and `VERIFY` checks are outside this range in `test01()`.

## Control Flow

There is no executable control flow inside this line range. It is compile-time test data. At runtime, later file-level code passes `double_fixed_precision_to_chars_test_cases_3` to a generic `handle_testcases` lambda, which iterates every record and calls either `to_chars(buffer, end, value, fmt, *precision)` or the overload without precision. Because every visible testcase has a precision value, these rows exercise the fixed-format precision overload.

The harness validates two paths for each row:

- a buffer exactly as long as the expected string must succeed, advance `result.ptr` to the end, and produce byte-for-byte output equal to `correct`;
- a buffer one byte too short must fail with `errc::value_too_large` and return the truncated end pointer.

## State And Invariants

The data is immutable `inline constexpr` state. The important local invariants are:

- all complete rows in this chunk use `chars_format::fixed`;
- each expected decimal string must have exactly the number of fractional digits implied by the precision field when the value is below the threshold where fixed precision becomes `0`;
- for positive exponents with precision `0`, the expected string is an exact integral fixed representation with no decimal point;
- many expected strings are split across adjacent literals, relying on C++ compile-time string literal concatenation;
- the first requested line is not a complete record: line 35438 is the last expected-string fragment for the previous testcase.

The exponent sequence visible in this chunk is broadly monotonic upward, moving from about `p-518` to `p+375`. It crosses the subnormal/normal-scale small-output region, the `0.x` fixed-output region, the around-one and moderate integer/fraction region, and then the huge integer region where fixed precision is zero.

## Dependencies

This chunk depends on definitions and includes outside the range:

- `double_to_chars_testcase`, `double_inf`, and `double_nan` are defined near the top of the file.
- `<charconv>` provides `std::to_chars`, `std::to_chars_result`, and `std::chars_format`.
- `<optional>` provides the precision field wrapper used by the testcase type.
- `<cstring>`-style functions used by the harness include `strlen`, `memset`, and `memcmp`.
- `<testsuite_hooks.h>` provides the `VERIFY` macro used by the runtime checks.
- `test01()` later names `double_fixed_precision_to_chars_test_cases_3` explicitly.

The expected outputs are externally derived from the Ryu printf fixed-format test corpus, as stated by comments at the owning array declaration before this chunk.

## Risks

The main risk is maintenance fragility in huge exact decimal literals. A single missing digit, misplaced quote, or changed precision value can silently alter what behavior is tested, and the visual density makes review hard. This is especially high around:

- chunk boundaries, because the slice starts mid-record and the array continues after the requested range;
- adjacent string literal splits, where formatting edits can alter concatenation or accidentally add/remove digits;
- precision transition points, where expected output changes from long `0.` strings with hundreds of fractional digits to precision-zero integer strings;
- very large positive exponent rows, where output strings are split into multiple fragments despite precision being `0`.

Compiler and library portability risk is intentional: the file is testing exact `std::to_chars` behavior for binary64 values, so failures may expose algorithmic differences in rounding, fixed-format digit generation, buffer length accounting, or overflow reporting.

## Unresolved Cross-Chunk References

This chunk is not self-contained. The opening record begins before line 35438, and the owning array begins at line 30257. The array continues after line 38768 through line 41040, so later chunks are needed to describe the remaining positive-exponent fixed precision cases and the closing brace of `double_fixed_precision_to_chars_test_cases_3`.

The runtime meaning of this data depends on `test01()` near the end of the file, which iterates the array and performs success and too-small-buffer assertions. The broader purpose also depends on preceding comments at the array declaration and on neighboring chunks that contain the first and last rows of the same all-binary-exponents dataset.
