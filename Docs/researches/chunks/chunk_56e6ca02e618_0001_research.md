# Chunk Research: chunk_56e6ca02e618_0001

Source path: `sources/llvm-project/libcxx/test/std/localization/locale.categories/category.numeric/locale.nm.put/facet.num.put.members/put_long_double.pass.cpp`
Line range: 1-6315

## Scope

This chunk is the opening slice of a large libc++ conformance test for `std::num_put<char, OutputIterator>::put` with the `long double` overload. It includes the LLVM license header, the tested standard signature, an `XFAIL` annotation for `win32-broken-printf-g-precision`, local test dependencies, helper facet classes, all of `test1`, all of `test2`, and the beginning of `test3`.

The visible test coverage is generated-looking assertion matrix code for default floating formatting, commented as `%g`. The chunk covers:

- `test1`: formatting `long double v = +0.`
- `test2`: formatting `long double v = -0.`
- start of `test3`: formatting `long double v = 1234567890.125`, through part of the `precision(0)` and `uppercase` branch

The chunk ends mid-block at line 6315 immediately after setting `ios.width(25)` inside `test3`'s custom-locale, uppercase, no-showpos, no-showpoint branch. The rest of `test3` and later tests are outside this requested range.

## APIs And Data Defined

- `typedef std::num_put<char, cpp17_output_iterator<char*> > F;` defines the tested facet type. The output iterator is the libc++ test iterator wrapper from `test_iterators.h`, not a standard stream iterator.
- `class my_facet : public F` exposes a public constructor forwarding an optional `refs` count to `std::num_put`. Each test creates `const my_facet f(1)` and calls `f.put(...)` directly.
- `class my_numpunct : public std::numpunct<char>` overrides:
  - `do_decimal_point()` to return `';'`
  - `do_thousands_sep()` to return `'_'`
  - `do_grouping()` to return the grouping pattern `"\1\2\3"`
- `test1()`, `test2()`, and the visible prefix of `test3()` allocate `char str[200]`, create the classic locale `lc`, create a derived locale `lg(lc, new my_numpunct)`, construct `my_facet`, configure an `std::ios ios(0)`, then call `f.put(cpp17_output_iterator<char*>(str), ios, '*', v)`.
- The result iterator is converted back to a raw pointer with `base(iter)`, and `std::string ex(str, base(iter))` captures exactly the emitted character range.

The line range contains 677 visible calls to `f.put`, each paired with one expected-string `assert(ex == "...")` and one `assert(ios.width() == 0)`.

## Control Flow

The test code is straight-line nested matrix expansion rather than algorithmic branching. The controlling axes visible in this chunk are:

- value under test: positive zero, negative zero, and the start of a large positive finite value
- precision: `0`, `1`, `6`, `16`, and `60` for `test1` and `test2`; only `precision(0)` is visible for `test3`
- uppercase flag: `std::nouppercase` and `std::uppercase`
- sign flag: `std::noshowpos` and `std::showpos`
- decimal flag: `std::noshowpoint` and `std::showpoint`
- locale: classic `lc` and custom `lg`
- width/alignment: `width(0)`, and `width(25)` with `std::left`, `std::right`, and `std::internal`

For each leaf case the flow is:

1. Mutate `ios` formatting state with precision, case, sign, showpoint, locale, width, and adjustment manipulators.
2. Call `my_facet::put` through the inherited `std::num_put` implementation.
3. Build a string from the output iterator range.
4. Assert the exact formatted spelling.
5. Assert that `num_put::put` reset `ios.width()` to `0`.

There are no loops, conditionals, exception handling blocks, or helper functions in this chunk. The many nested braces isolate repeated state changes and make the generated matrix explicit.

## State And Data Effects

- The mutable state under test is the `std::ios` formatting state: precision, uppercase, showpos, showpoint, active locale, field width, and adjustment field.
- `ios.width()` is intentionally set before each padded case and must be consumed by `put`; every visible leaf asserts that width is back to `0` afterward.
- The output state is the caller-provided `char str[200]` buffer written through `cpp17_output_iterator<char*>`. The buffer is not null-terminated by the test; the returned iterator bounds determine the string length.
- The custom locale changes decimal-point rendering from `.` to `;`. This is visible in cases such as `0;`, `-0;`, `1;e+09`, and `+1;e+09`.
- The custom `thousands_sep` and `grouping` definitions are part of the locale state, but in the visible zero and exponent-form cases they mostly do not create grouped integer output.
- `std::showpos` adds `+` for positive zero and the positive large value. Negative zero keeps its `-` sign regardless of `showpos`.
- `std::internal` padding differs from `std::right` only when a sign is present: padding is placed after `+` or `-`, for example `+***********************0` or `-***********************0`.
- `std::uppercase` changes exponent markers from `e` to `E` in the visible large-value cases. It has no visible effect on zero output.

## Dependencies

- Standard library dependencies: `<locale>`, `<ios>`, `<cassert>`, `<cstdio>`, `<streambuf>`, and `<cmath>`.
- libc++ test infrastructure dependencies: `test_macros.h` and `test_iterators.h`.
- The test directly exercises the library implementation of `std::num_put<char, cpp17_output_iterator<char*> >::put(..., long double)`.
- Formatting behavior depends on the C/library floating conversion backend used by libc++ for `long double`, which is why the file carries `XFAIL: win32-broken-printf-g-precision`.
- Locale substitution depends on `std::numpunct<char>` virtual hooks and `std::locale` facet ownership for `new my_numpunct`.
- The full test's execution entry point, `main`, is not in this chunk; these functions are only definitions here until called later.

## Risks And Invariants

- Exact spelling is the core invariant. Small differences in `long double` conversion precision, exponent formatting, decimal substitution, or sign handling will fail assertions.
- The test assumes the default floating format behaves like `%g` for the covered cases, including precision `0` treating the precision as one significant digit.
- Width consumption is tested for every visible call. A library implementation that formats correctly but forgets to reset `ios.width()` fails this test.
- Padding placement is sensitive to `adjustfield`: `left` appends fill characters, `right` prepends them, and `internal` inserts them after a sign but otherwise behaves like right alignment for unsigned output.
- Negative zero is intentional and high risk: losing the sign of `-0.` changes many `test2` expectations from `-0...` to `0...`.
- `showpoint` forces a decimal point and trailing zeroes according to precision. Under the custom locale the decimal point must be `;`, not `.`.
- The `char str[200]` buffer is large enough for visible expected strings, including precision `60` zero outputs. Future edits that increase precision or expected output length should account for this fixed buffer.
- Because this is generated-style matrix code, accidental manual edits can leave one combination inconsistent while neighboring combinations still pass visually similar review.

## Unresolved Cross-Chunk References

- `test3` continues after line 6315. The immediate continuation should finish the custom-locale padded cases for uppercase, no-showpos, no-showpoint, precision `0`, then continue through the remaining showpoint/showpos and later precision combinations.
- Later chunks are needed to identify all remaining tested values and format modes, including where non-default `floatfield` modes such as fixed, scientific, or hexfloat may appear.
- `main(int, char**)` is outside this chunk, so the call order and any conditional skips for `test1`, `test2`, `test3`, or later tests are unresolved here.
- Any special handling for infinity, NaN, or platform-specific `long double` behavior is outside this chunk even though `<cmath>` is included and the full file later references those values.
- The implementation under test is in libc++ locale/number formatting sources outside this test file; this chunk only specifies expected observable behavior.
