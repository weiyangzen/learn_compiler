# Chunk Research: chunk_6cd71b3a520a_0003

Source path: `sources/llvm-project/libcxx/test/std/localization/locale.categories/category.numeric/locale.nm.put/facet.num.put.members/put_double.pass.cpp`
Line range: 12592-14293

## Scope And Purpose

This chunk is the final slice of a libc++ conformance test for `std::num_put<char, cpp17_output_iterator<char*> >::put(iter_type, ios_base&, char_type, double)`. It covers the tail of `test6()`, where the value under test is the positive double `1234567890.125` formatted with `std::scientific(ios)`, and then the file-level `main()` that invokes all six test functions.

The line range starts in the middle of the `test6()` assertion matrix: line 12592 is already inside the `ios.precision(0)`, `std::nouppercase`, `std::noshowpos`, `std::showpoint`, classic-locale case. The setup for `test6()` and the first no-showpoint precision-0 assertions are immediately before this chunk.

## APIs And Test Surface

- The exercised API is `f.put(cpp17_output_iterator<char*>(str), ios, '*', v)`, where `f` is a `my_facet` derived from `std::num_put<char, cpp17_output_iterator<char*> >`.
- Each call writes formatted output into the local `char str[200]` buffer through `cpp17_output_iterator<char*>`.
- `base(iter)` from `test_iterators.h` is used to recover the raw `char*` after the output iterator returns, and `std::string ex(str, base(iter))` captures exactly the characters written.
- Each scenario asserts both the generated string and the postcondition `ios.width() == 0`.
- The visible `main(int, char**)` calls `test1()` through `test6()` and returns `0`; the visible chunk therefore closes the complete test file but does not define most of the helper types or earlier test functions.

The chunk checks scientific `%e`-style output for positive `1234567890.125` under these visible formatting dimensions:

- `precision(0)`: continued from the previous chunk, with expected forms such as `1.e+09`, `1;e+09`, `+1e+09`, `1E+09`, and `+1;E+09` depending on `showpoint`, locale, sign, and uppercase state.
- `precision(1)`: a full matrix around `1.2e+09` / `1;2e+09` and uppercase `1.2E+09` / `1;2E+09`.
- `precision(6)` and `precision(16)`: present only as empty blocks in this range, so they intentionally contribute no assertions here.
- `precision(60)`: a full matrix around `1.234567890125000000000000000000000000000000000000000000000000e+09` and uppercase `E+09`, with the custom locale replacing the decimal point with `;`.

## Control Flow

The control flow is a deeply nested, generated-style assertion matrix rather than algorithmic branching:

1. `test6()` has already selected `std::scientific(ios)` before this chunk.
2. The visible code mutates `ios` flags through `std::nouppercase`, `std::uppercase`, `std::noshowpos`, `std::showpos`, `std::noshowpoint`, `std::showpoint`, `std::left`, `std::right`, and `std::internal`.
3. It alternates between `ios.imbue(lc)` for `std::locale::classic()` and `ios.imbue(lg)` for the custom `my_numpunct` locale.
4. For each active locale/alignment/sign/showpoint/uppercase combination, it sets either `ios.width(0)` or `ios.width(25)`, calls `f.put(...)`, builds `ex`, and asserts the exact result.
5. The last visible control transfer is `main()`, which linearly invokes `test1()`, `test2()`, `test3()`, `test4()`, `test5()`, and `test6()`.

There are no loops, exceptions, allocations, or conditional branches in this chunk. The nested block structure exists to reset and scope stream state changes in a predictable order.

## State And Data

- Mutable state is held in the local `std::ios ios(0)` object initialized before the chunk. This chunk changes its precision, uppercase flag, showpos flag, showpoint flag, adjustment field, locale, and width.
- The tested numeric value `v` is `1234567890.125`, defined before this line range.
- `str` is reused as the output buffer for every assertion. The code does not clear it between calls because each expected string is constructed from `[str, base(iter))`, not from null termination.
- `ios.width(25)` is one-shot state. Every `f.put(...)` call must consume it and reset it to zero; every case asserts this postcondition.
- The fill character is always `'*'`, so width padding checks depend on exact output length.
- With `showpos`, `std::internal` padding is expected after the leading `+` and before the rest of the significand, for example `+*****************1.2e+09` in precision-1 cases. Without a sign, `internal` behaves like right padding for these positive scientific strings.
- The custom locale affects only the decimal point in these scientific outputs: `.` becomes `;`. The configured thousands separator and grouping from `my_numpunct` are not visibly used for scientific notation in this chunk.
- For `precision(60)`, all width-25 alignments produce no padding because the formatted representation is already longer than the requested width.

## Dependencies And Integration Points

- Standard-library dependencies visible from the file setup are `<locale>`, `<ios>`, `<cassert>`, `<streambuf>`, and `<cmath>`.
- Test-suite dependencies are `test_macros.h` and `test_iterators.h`; this chunk specifically depends on `cpp17_output_iterator` and `base(iter)`.
- `my_facet`, `my_numpunct`, `F`, `lc`, `lg`, `f`, `str`, `v`, and `ios` are declared before the chunk.
- The expected strings depend on the C/C++ floating formatting rules used by `num_put` for `scientific`, precision, uppercase, sign, showpoint, locale decimal point substitution, field width, fill, and adjustment.
- The file has an earlier `XFAIL: win32-broken-printf-g-precision` annotation. This chunk itself uses scientific formatting, but the whole test is still governed by the file-level lit metadata.

## Risks And Invariants

- The chunk starts mid-case, so reading it alone can make the first assertions appear to lack setup for precision, flags, locales, `str`, `ios`, and `v`.
- The assertion matrix is repetitive and syntactically fragile. A single copied expected string, padding count, exponent letter, decimal character, or sign placement error would compile but fail only one narrow case.
- `ios.width()` reset is part of the behavioral contract under test. Removing those assertions would miss regressions where `num_put::put` formats correctly but leaves stream width state stale.
- The custom locale cases must use `;` only where a decimal point appears. Scientific exponent syntax remains `e+09` or `E+09`; grouping and thousands separators are not expected in the significand or exponent.
- `std::showpoint` has no visible effect for precision-1 and precision-60 scientific output because those formats already contain fractional digits; it is meaningful for precision-0 cases by forcing `1.e+09` / `1;E+09`.
- Empty `precision(6)` and `precision(16)` blocks are suspicious if viewed without generation context, but they are explicitly present in the source. A merged report should verify whether neighboring chunks or generator policy explain why no assertions are emitted for those precisions in `test6()`.
- The `char str[200]` buffer is large enough for the visible expected strings, including precision-60 output with padding not applied. If future precision cases grow beyond this, the raw output-iterator buffer would need review.

## Unresolved Cross-Chunk References

- Lines before 12592 define the file header, lit metadata, includes, `F`, `my_facet`, `my_numpunct`, and `test1()` through the start of `test6()`.
- The beginning of `test6()` at lines 12496-12591 sets up the buffer, locales, facet, value, `std::ios`, scientific mode, and the first precision-0 no-showpoint assertions.
- Previous chunks cover `test1()` through `test5()`, including `%g`, fixed `%f`, negative zero scientific cases, and earlier positive-value fixed/scientific matrices needed to understand coverage symmetry.
- The implementation of `std::num_put::put`, `cpp17_output_iterator`, and the libc++ locale/facet internals under test are outside this source file.
- The reason `precision(6)` and `precision(16)` are empty in `test6()` is not explained locally; this may be generator-driven or intentionally reduced coverage.
