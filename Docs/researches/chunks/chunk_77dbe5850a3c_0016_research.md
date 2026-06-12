# Chunk Research: chunk_77dbe5850a3c_0016

Source: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 47382-50809

## Scope

This chunk is a contiguous middle slice of `double_fixed_precision_to_chars_test_cases_4[]`, the `std::to_chars` double fixed-precision table introduced earlier in the file. The surrounding comment identifies this table as testing the maximum double mantissa, which generates the most digits for each exponent.

The range is entirely test data. It contains no function definitions, branches, loops, or local mutation. Each visible full entry is a `double_to_chars_testcase` initializer of the form:

```cpp
{0x1.fffffffffffffp<exp>, chars_format::fixed, <precision>, "<expected decimal>"},
```

## APIs And Data Contracts

- Uses the local `double_to_chars_testcase` aggregate-like helper type, whose fields are `double value`, `chars_format fmt`, `optional<int> precision`, and `const char* correct`.
- Uses the `double_to_chars_testcase(double, chars_format, int, const char*)` constructor because every entry in this chunk supplies an explicit precision.
- Uses `std::chars_format::fixed` for every testcase in the chunk.
- The expected output strings are adjacent C++ string literals. The compiler concatenates them into one `const char*` expected decimal representation.
- The chunk contributes to later `std::to_chars` validation through the shared test harness, which calls the precision overload when `precision` is present:
  `to_chars(buffer, buffer + correct_len, value, fmt, *precision)`.

## Covered Test Values

- The chunk starts inside the expected string for the `0x1.fffffffffffffp-358` testcase. That testcase begins before the requested range at line 47379 and has precision `410`.
- The first complete testcase starting inside this chunk is `0x1.fffffffffffffp-357`, with `chars_format::fixed` and precision `409`.
- The range then continues monotonically through maximum-mantissa double literals up to `0x1.fffffffffffffp+766`.
- For negative and small positive exponents, precision decreases as the exponent increases, preserving exact fixed decimal output after the decimal point.
- Around `0x1.fffffffffffffp+52`, precision reaches `0`; from there through the high positive exponent entries, expected fixed output is an integer decimal string with no decimal point.
- The last visible testcase start is `0x1.fffffffffffffp+766`, but its expected string continues past this chunk at line 50810.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is supplied by the later `test01()` harness:

- Iterates over the testcase arrays with structured binding.
- Computes `correct_len = strlen(correct)`.
- Calls `std::to_chars` with an exactly sized buffer and verifies success, pointer advancement, and byte-for-byte equality with `correct`.
- Calls `std::to_chars` again with a one-byte-short buffer and verifies `errc::value_too_large` and the returned pointer.

This chunk therefore affects control flow only by adding entries to the array consumed by that loop.

## State And Invariants

- All data is `inline constexpr`, so this chunk contributes compile-time initialized read-only test data.
- Entry order is significant for human review and generation consistency: exponent values increase by one each testcase.
- Precision is part of the expected behavior being tested, not metadata. Changing a precision changes which `to_chars` overload result is expected.
- Decimal strings must remain exact, including leading zero runs, trailing digits, absence or presence of the decimal point, and line-level string literal concatenation.
- Since the table uses maximum significand values, many strings are intentionally very long and exercise conversion-table bounds and carry/rounding behavior in fixed formatting.

## Dependencies

- Depends on earlier declarations in this file: `using namespace std`, `double_to_chars_testcase`, and the opening of `double_fixed_precision_to_chars_test_cases_4[]`.
- Depends on `<charconv>` for `std::to_chars`, `std::to_chars_result`, `std::chars_format`, and `std::errc`.
- Depends on `<optional>` through the testcase type's `optional<int> precision`.
- Depends on `<cstring>` for the later `strlen`, `memset`, and `memcmp` checks.
- Depends on `<testsuite_hooks.h>` for `VERIFY`.
- Requires the file-level DejaGnu constraints: C++17, IEEE floating point, and a size32plus target.

## Risks

- Boundary risk: the chunk starts and ends inside testcases. Editing or regenerating only this chunk can easily break string-literal concatenation or leave a partial testcase inconsistent with neighboring chunks.
- Data corruption risk is high because most expected strings are long exact decimal constants; a single digit change changes test semantics while remaining syntactically valid C++.
- Precision/string mismatch risk: each decimal expected value is tied to both the hex floating literal and the explicit fixed precision.
- Build/readability risk: the table is huge and generated-looking; manual edits are hard to review without independent regeneration or a high-precision oracle.
- Runtime coverage risk: failures from this chunk will surface only as generic `VERIFY` failures in the common harness unless the harness is augmented elsewhere to report the specific testcase.

## Unresolved Cross-Chunk References

- The `0x1.fffffffffffffp-358` testcase begins before this chunk at lines 47379-47381; this chunk contains only the tail of its expected string and closing initializer.
- The `0x1.fffffffffffffp+766` testcase continues after this chunk at line 50810; this chunk does not contain its full expected string or closing initializer.
- The array declaration, table-opening comment, and earlier exponent coverage are outside this chunk.
- The remaining entries after `p+766`, the closing brace for `double_fixed_precision_to_chars_test_cases_4[]`, and subsequent precision tables are outside this chunk.
- The test runner `test01()` and `main()` are outside this chunk, so execution details are inferred from later file structure rather than implemented here.
