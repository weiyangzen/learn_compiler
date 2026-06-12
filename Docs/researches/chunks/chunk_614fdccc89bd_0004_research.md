# Chunk Research: chunk_614fdccc89bd_0004

Source path: `sources/llvm-project/libcxx/test/std/localization/locale.categories/category.numeric/locale.nm.put/facet.num.put.members/put_long_double.pass.cpp`
Line range: 18855-22674

## Scope

This chunk is the tail of a large libc++ conformance test for the `std::num_put` facet member that formats `long double` values through an output iterator. The requested range starts inside the end of `test8()`, then contains all of `test9()`, all of `test10()`, and `main()`.

The visible test body is generated-style assertion code. It exercises `my_facet::put(cpp17_output_iterator<char*>, std::ios&, char fill, long double)` with `'*'` fill, builds the produced substring as `std::string ex(str, base(iter))`, compares it to an exact expected spelling, and verifies `ios.width() == 0` after each insertion.

Visible assertion coverage in this chunk:

- 20 inherited `f.put` checks from the end of fixed-format `test8()`.
- 192 `f.put` checks in `test9()` for `-0.` in scientific format.
- 192 `f.put` checks in `test10()` for `1234567890.125` in scientific format.
- 384 width-reset checks across `test9()` and `test10()`, plus the inherited width-reset checks from the `test8()` tail.

## APIs And Data

The chunk uses these test-local APIs and standard library APIs:

- `my_facet f(1)`: the numeric output facet under test. Its definition is outside this chunk, but visible calls prove it exposes a `put` overload compatible with `long double`.
- `cpp17_output_iterator<char*>`: output iterator wrapper passed to `f.put`; `base(iter)` recovers the resulting raw pointer position used to construct the result string.
- `std::ios ios(0)`: stream state object used only for formatting flags, locale, precision, and width.
- `std::locale::classic()` and `std::locale lg(lc, new my_numpunct)`: classic and custom numeric punctuation locales. From expected strings in this chunk, the custom punctuation changes the decimal point from `.` to `;`, and in the inherited fixed-format tail also applies digit grouping with `_`.
- Formatting manipulators: `std::scientific`, `std::nouppercase`, `std::uppercase`, `std::noshowpos`, `std::showpos`, `std::noshowpoint`, `std::showpoint`, `std::left`, `std::right`, and `std::internal`.
- `ios.precision(...)` and `ios.width(...)`: test dimensions for precision and padding behavior.
- `assert`: validates exact formatted output and verifies width reset.
- `INFINITY` and `std::nan("")` appear in `main()` as unused value declarations, likely placeholders for generated test cases handled in earlier functions or omitted generated sections.

The visible values under test are:

- End of `test8()`: `long double v = 1234567890.125` in fixed format, continuing from earlier lines.
- `test9()`: `long double v = -0.` with `std::scientific(ios)`.
- `test10()`: `long double v = 1234567890.125` with `std::scientific(ios)`.

## Control Flow

The control flow is straight-line nested test enumeration. There are no loops, branches, helper calls with conditional behavior, exceptions, or early returns visible in the chunk.

The `test8()` tail finishes fixed-format positive-number coverage for precision 6. It checks classic and custom locales, `showpos`, `showpoint`, all three alignments plus width zero, and exact padding placement. Its later `ios.precision(16)` and `ios.precision(60)` blocks are empty in this chunk.

`test9()` initializes local state, sets scientific format, and tests `-0.`. Populated precision blocks are 0, 1, and 6; precision 16 and 60 blocks are empty. For each populated precision it enumerates:

- lowercase and uppercase exponent markers (`e` / `E`);
- `noshowpos` and `showpos`, where the negative sign remains the visible sign in both modes;
- `noshowpoint` and `showpoint`, where precision 0 distinguishes `-0e+00` from `-0.e+00` and custom locale variants like `-0;e+00`;
- classic and custom locales;
- width 0 and width 25 with `left`, `right`, and `internal` adjustment.

`test10()` initializes the same local state, sets scientific format, and tests `1234567890.125`. Populated precision blocks are 0, 1, and 60; precision 6 and 16 blocks are empty. It enumerates the same flag, locale, width, and alignment matrix. At precision 0, examples include `1e+09`, `1.e+09`, `+1E+09`, and custom-locale forms such as `1;E+09`. At precision 1, examples include `1.2e+09` and `+1;2E+09`. At precision 60, the output is longer than width 25, so all width/alignment modes produce the unpadded long scientific string.

`main()` calls `test1()` through `test10()` in order, then constructs `lc`, `lg`, and `f`, declares several unused `long double` values for infinity, NaN, and zero, and returns 0.

## State And Side Effects

State is deliberately local and reset through explicit manipulator calls:

- `ios` carries formatting state across nested blocks. Each test case explicitly sets the relevant precision, case, sign, showpoint, locale, width, and alignment before calling `f.put`.
- `ios.imbue(lc)` and `ios.imbue(lg)` switch locale-dependent formatting. The expected strings confirm decimal-point substitution for scientific output and grouping/decimal substitution in the fixed-format tail.
- `ios.width(25)` is a one-shot setting. Every `f.put` call asserts `ios.width() == 0`, ensuring the facet consumes and resets width according to iostream rules.
- `std::left`, `std::right`, and `std::internal` mutate the adjustment field in `ios`; the code relies on setting the desired alignment before each padded case.
- `str` is a stack buffer reused for all output. Correctness depends on constructing `ex` from the returned iterator position rather than requiring null termination.
- The custom locale owns a dynamically allocated `my_numpunct` through `std::locale` facet ownership.

There is no file I/O, heap ownership outside locale facet construction, global mutation visible in this chunk, threading, or external process interaction.

## Dependencies

Visible dependencies on definitions outside this chunk:

- `my_facet`, likely a test facet derived from `std::num_put<char, cpp17_output_iterator<char*>>`.
- `my_numpunct`, the custom numeric punctuation facet whose behavior is inferred from expected `;` decimal points and `_` grouping.
- `cpp17_output_iterator` and `base(iter)`, probably test support utilities for C++17 output iterator compatibility.
- Includes for `<cassert>`, `<ios>`, `<locale>`, `<string>`, `<cmath>`, and any libc++ test support headers are outside the requested range.
- Earlier functions `test1()` through `test8()` are outside or partially outside this chunk, but `main()` depends on all of them being defined.

The chunk also depends on standard locale and iostream formatting semantics for `long double`, especially `num_put` behavior for scientific notation, sign handling, locale decimal point replacement, padding, uppercase exponent markers, precision, and width reset.

## Risks And Invariants

- Boundary risk: line 18855 starts mid-assertion sequence inside `test8()`. The chunk lacks that function's setup, the active value declaration, and earlier fixed-format cases.
- Boundary risk: shared helper definitions and includes are not visible. The report can infer their roles from use, but not their exact implementation.
- The file is exact-output sensitive. Small changes in `long double` formatting, exponent width, rounding, sign of negative zero, NaN/infinity spelling, or locale punctuation behavior can break assertions.
- Negative zero is intentionally distinct from positive zero in `test9()`. The expected strings require a leading `-` even when `showpos` is set.
- `std::internal` padding has sign-specific behavior. For signed outputs it pads after the sign, such as `-*******************0e+00` or `+*******************1e+09`; for unsigned positive output it behaves like right adjustment in these cases.
- Width 25 only pads when the formatted string is shorter than 25. Precision-60 cases in `test10()` are longer than the width, so the expected strings contain no fill characters for any alignment mode.
- Custom locale expectations for scientific notation replace only the decimal point in the mantissa; exponent spelling and sign remain standard. In the fixed-format tail, custom grouping is also visible.
- Empty precision blocks are meaningful generated omissions. `test8()` has empty precision 16/60 blocks; `test9()` has empty precision 16/60 blocks; `test10()` has empty precision 6/16 blocks. Coverage accounting should not assume every precision marker has assertions.
- The stack buffer is `char str[200]`. The longest visible precision-60 strings fit, but any future generated precision increase would need buffer-size review.
- The unused declarations in `main()` suppress unused warnings for generated values but do not test formatting. Treating them as coverage would be misleading.

## Unresolved Cross-Chunk References

- The start and most of `test8()` are before this range, including its local setup and earlier fixed-format cases for `1234567890.125`.
- The definitions of `my_facet`, `my_numpunct`, `cpp17_output_iterator`, and `base` are outside this chunk.
- Header includes, test macros, feature gates, and any `LIBCPP`-specific annotations are outside this chunk.
- `test1()` through `test7()` are outside this chunk; `main()` invokes them before the visible `test8()` through `test10()` tail coverage completes.
- Infinity and NaN formatting behavior is only referenced through unused declarations in this chunk. Actual assertions for those values, if present, are in earlier chunks.
