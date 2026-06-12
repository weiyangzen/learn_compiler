# Chunk Research: chunk_78db4689dbba_0003

Source path: `sources/llvm-project/libcxx/test/std/localization/locale.categories/category.numeric/locale.nm.put/facet.num.put.members/put_long_double.pass.cpp`
Line range: 12652-18854

## Scope

This chunk is a middle slice of a large libc++ conformance test for:

`std::num_put<char, cpp17_output_iterator<char*> >::put(iter_type, ios_base&, char_type, long double) const`

The range is generated-style assertion code. It starts inside `test6()` after a `put` call for fixed-format positive zero, contains the remainder of `test6()`, contains all of `test7()`, and then enters `test8()` before ending mid-assertion block.

Visible coverage:

- Tail of `test6()`: `long double v = +0.;`, `std::fixed(ios)`, `%f`-style fixed formatting, mostly precision `6`, `16`, and `60`.
- Full `test7()`: `long double v = -0.;`, `std::fixed(ios)`, precision `0`, `1`, `6`, `16`, and `60`.
- Beginning/middle of `test8()`: `long double v = 1234567890.125;`, `std::fixed(ios)`, precision `0`, `1`, and part of precision `6`.

The chunk contains 671 complete `assert(ex == ...)` checks in the requested range. Every complete output check is paired with `assert(ios.width() == 0)`, verifying that `num_put::put` resets the stream width after formatting.

## APIs And Local Test Objects

The tested API is `my_facet::put`, inherited from the file-level typedef `F`, where `F` is `std::num_put<char, cpp17_output_iterator<char*> >`. Each assertion block calls:

`f.put(cpp17_output_iterator<char*>(str), ios, '*', v)`

Then it builds `std::string ex(str, base(iter))` and compares the emitted characters to a hard-coded expected result.

Objects and APIs visible or depended on by this chunk:

- `char str[200]`: reusable output buffer for each test function.
- `std::locale lc = std::locale::classic()`: classic locale, decimal point `.` and no grouping for fixed output.
- `std::locale lg(lc, new my_numpunct)`: custom locale from earlier in the file; its visible effects in this chunk are decimal point `;`, thousands separator `_`, and grouping pattern that formats `1234567890` as `1_234_567_89_0`.
- `const my_facet f(1)`: local num_put facet wrapper used for all calls.
- `std::ios ios(0)`: standalone stream state object mutated by manipulators.
- `cpp17_output_iterator<char*>` and `base(iter)`: test iterator adapter from `test_iterators.h`, used to exercise output-iterator conformance while recovering the raw pointer after formatting.

The chunk does not define new reusable production APIs. It defines one complete test function, `test7()`, and contains partial bodies of `test6()` and `test8()`.

## Control Flow

Control flow is a deeply nested exhaustive matrix over stream formatting state. For each value and precision group, the test toggles:

- `std::nouppercase(ios)` and `std::uppercase(ios)`.
- `std::noshowpos(ios)` and `std::showpos(ios)`.
- `std::noshowpoint(ios)` and `std::showpoint(ios)`.
- `ios.imbue(lc)` and `ios.imbue(lg)`.
- `ios.width(0)` and `ios.width(25)`.
- Alignment via `std::left(ios)`, `std::right(ios)`, and `std::internal(ios)`.

For each leaf, the same sequence runs: set width and alignment as needed, call `f.put`, construct `ex` from the output buffer range, compare to a literal, then assert that `ios.width()` has been cleared.

The uppercase branch is intentionally still exercised under `std::fixed`. For these finite fixed decimal values there is no exponent marker or alphabetic spelling, so uppercase generally does not change expected text. It still verifies that the flag does not accidentally perturb fixed numeric formatting.

## State And Expected Formatting Behavior

The only mutable state in this chunk is the local `std::ios` object and the stack output buffer. The important state effects are:

- `std::fixed(ios)` forces fixed decimal formatting.
- `ios.precision(n)` means exactly `n` digits after the decimal point for fixed formatting.
- `ios.width(25)` adds `'*'` fill when the formatted output is shorter than 25 characters.
- `std::left` pads after the formatted number.
- `std::right` pads before the formatted number.
- `std::internal` pads between a sign and the magnitude for signed results; for unsigned/no-sign results it behaves like right alignment.
- `num_put::put` must reset width to zero after each insertion.
- `ios.imbue(lg)` changes the decimal point from `.` to `;` and applies grouping with `_` separators for the large finite value in `test8()`.

Notable expected outputs visible in the chunk:

- Positive zero in fixed mode: precision `6`, `16`, and `60` produces `0.000000`, `0.0000000000000000`, and a 60-zero fractional form. Under `showpos`, the same forms gain `+`.
- Negative zero in fixed mode: precision `0` without `showpoint` is `-0`; with `showpoint` it is `-0.` or `-0;`. Precision `1`, `6`, `16`, and `60` append that many fractional zeros. `showpos` does not replace or duplicate the negative sign.
- Large positive finite value in `test8()`: precision `0` produces `1234567890` or grouped `1_234_567_89_0`; `showpoint` appends `.` or `;`. Precision `1` produces `1234567890.1` or `1_234_567_89_0;1`. Precision `6` produces `1234567890.125000` or `1_234_567_89_0;125000` in the completed part of this chunk.
- For formatted strings longer than width 25, especially precision `60`, no padding is added and width is still reset to zero.

## Dependencies

This chunk depends on definitions outside the requested range:

- Includes: `<locale>`, `<ios>`, `<cassert>`, `<cstdio>`, `<streambuf>`, `<cmath>`, `test_macros.h`, and `test_iterators.h`.
- File-level typedef `F` for `std::num_put<char, cpp17_output_iterator<char*> >`.
- `my_facet`, which exposes construction of the tested facet.
- `my_numpunct`, whose `do_decimal_point`, `do_thousands_sep`, and `do_grouping` determine the `lg` expected strings.
- `main`, later in the file, which calls `test6()`, `test7()`, and `test8()`.
- The standard library implementation of `std::num_put` and the platform C formatting backend it may delegate to. The file has a top-level `XFAIL: win32-broken-printf-g-precision`, though this fixed-format chunk itself is not the `%g` precision case named by that marker.

## Risks And Invariants

- The test is highly sensitive to exact formatting semantics for signed zero. Losing the sign on `-0.` or treating `showpos` as applicable to negative zero would fail many assertions in `test7()`.
- Locale behavior is part of the oracle. The grouped strings for `1234567890.125` depend on `my_numpunct`'s nonstandard `"\1\2\3"` grouping and must remain synchronized with that facet.
- `std::internal` padding is a key invariant for signed values: examples include `+****************0.000000` and `-****************0.000000`, where fill follows the sign. For values without a sign, internal padding is expected to match right padding.
- `ios.width()` reset is checked after every completed formatting call. Any implementation that leaves width at 25 after `put` fails even if emitted text is correct.
- The fixed precision `60` cases intentionally exceed width 25. They verify that width does not truncate or pad long outputs, but these long literals make the test brittle to any platform-specific long double formatting differences.
- The output buffer is reused without visible clearing in this chunk. Correctness relies on constructing `ex` only from `str` to `base(iter)`, so stale trailing data must not matter.
- The chunk boundaries cut through statement blocks. Standalone reasoning over this range must account for state set before line 12652 and assertions completed after line 18854.

## Unresolved Cross-Chunk References

- The chunk starts at line 12652 inside a `test6()` block. The preceding lines contain the actual `f.put(...)` call and establish the active state: fixed positive zero, precision `6`, showpoint branch, custom locale `lg`, width `0`.
- Earlier lines in `test6()` cover precision `0` and `1`, and the beginning of precision `6`; they are needed for the full positive-zero fixed-format matrix.
- Lines after 14299 close `test6()`, then `test7()` is complete in this chunk from its declaration through its closing brace.
- `test8()` starts in this chunk at line 17265 but is incomplete here. The requested range ends at line 18854 immediately after a `f.put(...)` call in the precision-6, uppercase, noshowpos, showpoint, classic-locale, internal-alignment branch. The construction of `ex`, expected string assertion, width reset assertion, and all remaining `test8()` precision/showpos/locale cases are in the next chunk.
- The file-level `main()` that invokes these test functions is outside this chunk.
