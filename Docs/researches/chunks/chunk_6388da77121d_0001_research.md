# Chunk Research: chunk_6388da77121d_0001

Source: `sources/llvm-project/libcxx/test/std/localization/locale.categories/category.numeric/locale.nm.put/facet.num.put.members/put_double.pass.cpp`
Line range: 1-6302

## Scope

This chunk is the opening 6302 lines of a libc++ conformance test for `std::num_put<char, OutputIterator>::put(..., double)`. It contains the file prologue, includes, local test facet definitions, all of `test1()`, all of `test2()`, and the beginning of `test3()`. The exercised behavior is double formatting through `num_put` under many combinations of stream precision, `fmtflags`, locale punctuation, width, fill, and alignment.

## APIs And Entry Points

- Tested standard API: `std::num_put<char, cpp17_output_iterator<char*> >::put(iter_type, std::ios_base&, char_type fill, double) const`.
- Local typedef: `F` aliases `std::num_put<char, cpp17_output_iterator<char*> >`.
- Local facet `my_facet` derives from `F` and exposes only an explicit `refs` constructor. It is used to call `put` directly without relying on stream insertion.
- Local punctuation facet `my_numpunct` derives from `std::numpunct<char>` and overrides:
  - `do_decimal_point()` to return `';'`.
  - `do_thousands_sep()` to return `'_'`.
  - `do_grouping()` to return `"\1\2\3"`, producing right-to-left groups of 1, then 2, then repeated 3 digits.
- Test entry points visible in this chunk:
  - `test1()` begins at line 42 and fully tests default floating formatting for `+0.0`.
  - `test2()` begins at line 3001 and fully tests default floating formatting for `1234567890.125`.
  - `test3()` begins at line 5960 and is only partially included; this chunk covers its setup and early fixed-format zero cases through line 6302.
- The file-level `main()` and calls to `test1()` through `test6()` are outside this chunk, starting near the end of the full file.

## Control Flow

1. Lines 1-23 declare the libc++ test target, include standard headers used by the test, and include libc++ test support headers `test_macros.h` and `test_iterators.h`.
2. Lines 25-40 define the local facet types used by every test function in this file.
3. `test1()` allocates a `char str[200]`, constructs the classic locale `lc`, constructs `lg` by installing `my_numpunct` into `lc`, and creates `const my_facet f(1)`. It then formats `double v = +0.` using default floating notation, corresponding to `%g` behavior.
4. `test1()` iterates through precision values `0`, `1`, `6`, `16`, and `60`. For each precision it tests both `nouppercase` and `uppercase`, both `noshowpos` and `showpos`, both `noshowpoint` and `showpoint`, both locales `lc` and `lg`, and widths `0` and `25` with `left`, `right`, and `internal` alignment where width is nonzero.
5. Every leaf case in `test1()` calls `f.put(cpp17_output_iterator<char*>(str), ios, '*', v)`, builds `std::string ex(str, base(iter))`, asserts the exact formatted output, and asserts that `ios.width()` has been reset to `0`.
6. `test2()` repeats the same default floating `%g` test matrix for `double v = 1234567890.125`. It verifies exponential notation at lower precision, uppercase exponent spelling under `uppercase`, fixed-looking decimal output at higher precision, locale decimal replacement, and locale digit grouping when the formatted integer part is eligible for grouping.
7. `test3()` resets the same local state, sets `std::fixed(ios)`, and begins `%f`-style fixed formatting tests for `double v = +0.`. Within the visible range it covers `precision(0)`, `nouppercase`, both sign and showpoint modes, both locales, and the first `uppercase`/`noshowpos`/`noshowpoint` classic-locale block. The chunk ends immediately after an assertion at line 6302, before that block finishes.

## State And Data Flow

- Each test function owns its buffer, locale objects, facet object, `double` value, and `std::ios ios(0)` state. No global mutable state is introduced in this chunk.
- Formatting state is carried in `ios`: `precision`, `floatfield`, `uppercase`, `showpos`, `showpoint`, `width`, and adjustment flags are repeatedly mutated before each `put` call.
- The output iterator writes into the raw `char str[200]` buffer. The returned iterator is converted with `base(iter)` from `test_iterators.h`, and the half-open range `[str, base(iter))` is copied into `std::string ex` for comparison.
- The fill character is always `'*'`. Width padding expectations verify `left`, `right`, and `internal` placement. For positive values with `showpos`, `internal` keeps the leading `+` before the fill characters.
- `ios.width()` is intentionally set before many calls and then asserted back to `0` after every `num_put::put`, confirming the standard width-reset side effect.
- The classic locale preserves `'.'` as the decimal point and has no visible thousands separator in these expected strings. The custom locale changes decimal points to `';'` and, when grouping applies to a nontrivial integer part, inserts separators such as `1_234_567_89_0`.
- `std::uppercase` affects exponent letters in default floating exponential cases, changing `e` to `E`. It has no visible effect for zero cases without exponents and no visible effect on the fixed-format zero cases shown here.

## Dependencies

- C++ standard library headers: `<locale>`, `<ios>`, `<cassert>`, `<streambuf>`, and `<cmath>`. In this visible chunk, `<cmath>` is included but not yet used; later chunks likely use it for special floating values.
- libc++ test support:
  - `test_iterators.h` provides `cpp17_output_iterator` and `base(iter)`.
  - `test_macros.h` supplies common libc++ test macros, though no macro from it is visibly used in this range.
- The test is marked `XFAIL: win32-broken-printf-g-precision`, indicating known platform sensitivity around `%g` precision behavior on affected Windows configurations.
- Runtime behavior depends on the implementation's `num_put` formatting pipeline, its C/POSIX formatting backend, locale punctuation application, and iostream width/alignment semantics.

## Risks And Edge Cases

- The file is a generated or mechanically expanded test matrix. Manual edits to individual expected strings are error-prone because many cases differ only by one flag, locale, or fill placement.
- The exact `%g` behavior at precision `0`, especially exponent selection and significant digit handling, is platform-sensitive enough to require the existing Windows XFAIL.
- Very high precision (`60`) produces long output strings. The local buffer is `char str[200]`, which is sufficient for the visible expected outputs but depends on the matrix staying within that bound.
- Locale grouping for `1234567890.125` is intentionally unusual because `"\1\2\3"` creates outputs such as `1_234_567_89_0`; this is easy to misread as an incorrect grouping pattern if the custom facet definition is not considered.
- Many width `25` assertions become no-padding cases once the formatted numeric text exceeds the width, especially at precision `60`. Those assertions still matter because they verify width reset even when padding is not emitted.
- The chunk boundary cuts through a nested block in `test3()`, so local control-flow balance and complete fixed-format coverage cannot be determined from this chunk alone.
- `std::ios ios(0)` is reused through deeply nested flag changes. The code relies on manipulators replacing only the intended flags while preserving prior precision and other state.

## Unresolved Cross-Chunk References

- `test3()` continues after line 6302. The custom-locale uppercase `noshowpos`/`noshowpoint` block and the rest of the fixed-format zero matrix are outside this chunk.
- Later chunks define and/or complete `test4()`, `test5()`, and `test6()`, which likely cover additional values or floatfield modes such as scientific/hex formatting and special values.
- `main()` is outside this chunk, so this chunk alone does not show how the test functions are sequenced or what final process return value is expected.
- The uses of `<cmath>` are not resolved in this range; any `isinf`, `isnan`, or special floating-point value checks must be inspected in later chunks.
- Any complete assessment of this source file's total assertion count, full line balance, and final coverage matrix requires merging this chunk with the remaining chunk reports.
