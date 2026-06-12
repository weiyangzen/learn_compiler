# Chunk Research: chunk_6cd760d040b1_0002

Source path: `sources/llvm-project/libcxx/test/std/localization/locale.categories/category.numeric/locale.nm.put/facet.num.put.members/put_double.pass.cpp`  
Line range: 6303-12591

## Scope

This chunk is a large, repetitive libc++ conformance-test slice for `std::num_put<char, cpp17_output_iterator<char*>>::put(..., double)`. It exercises formatting of `double` values through a custom `my_facet`, a `std::ios` formatting state, classic locale punctuation, and a custom `my_numpunct` locale that changes decimal point to `';'`, thousands separator to `'_'`, and grouping to `"\1\2\3"`.

The range begins inside `test3()` at the end of one already-started assertion block for fixed-format positive zero. It then covers the rest of `test3()`, all of `test4()` and `test5()`, and the opening of `test6()` through a partially visible assertion setup. It does not include the file-level fixture definitions, the start of `test3()`, the rest of `test6()`, or `main()`.

## APIs And Test Surface

- The tested API is `my_facet::put(cpp17_output_iterator<char*>(str), ios, '*', v)`, inherited from `std::num_put<char, cpp17_output_iterator<char*>>`.
- Each call writes into `char str[200]`, returns an output iterator, and converts the produced range into `std::string ex(str, base(iter))`.
- Every complete visible call checks two invariants: the exact formatted string and `ios.width() == 0` after insertion.
- Formatting dimensions covered in this chunk are:
  - numeric value: `+0.0`, `1234567890.125`, `-0.0`, and the start of another `1234567890.125` test;
  - floatfield: fixed `%f` in `test3()`/`test4()`, scientific `%e` in `test5()` and the start of `test6()`;
  - precision: full visible coverage for `test3()` precision 1, 6, 16, and 60 plus the tail of precision 0; `test4()` and `test5()` precision 0, 1, and 6 with empty precision 16 and 60 blocks; `test6()` begins precision 0 only;
  - flags: `nouppercase`/`uppercase`, `noshowpos`/`showpos`, `noshowpoint`/`showpoint`;
  - locale: classic `lc` and custom `lg`;
  - width and adjustment: width 0 and width 25 under `left`, `right`, and `internal`, with `'*'` fill.

## Control Flow

The control flow is straight-line nested test enumeration. For each value and format mode, the code mutates one `std::ios ios(0)` object through manipulators, then repeatedly calls `f.put()` under a Cartesian product of flags, locales, widths, and alignment modes.

`test3()` continues fixed-format positive-zero checks. The chunk starts at the final `ios.width() == 0` check of a block that began before line 6303, then continues custom-locale, showpoint, showpos, uppercase, and higher-precision cases. With fixed `+0.0`, precision 0 produces `0` or `0.` when `showpoint` is set; precision 1 and above produce decimal zeros such as `0.0`, `0.000000`, and long zero tails. Under the custom locale the decimal point becomes `;`.

`test4()` constructs `v = 1234567890.125`, sets `std::fixed(ios)`, and validates fixed decimal output. Precision 0 rounds/truncates to `1234567890` with optional decimal point under `showpoint`; precision 1 yields `1234567890.1`; precision 6 yields `1234567890.125000`. In the custom locale, integer grouping is applied as strings such as `1_234_567_89_0` and the decimal separator becomes `;`. `showpos` adds `+`, and `internal` padding places fill characters after the sign, e.g. `+***1_234_567_89_0;125000`.

`test5()` constructs `v = -0.0`, sets `std::scientific(ios)`, and validates scientific notation. Precision 0 produces forms such as `-0e+00` and `-0.e+00`; precision 1 produces `-0.0e+00`; precision 6 produces `-0.000000e+00`. `uppercase` switches the exponent marker to `E`. The custom locale changes only the decimal point in the mantissa, e.g. `-0;000000e+00`; no thousands grouping is relevant for the zero mantissa. `internal` padding preserves the sign at the front and inserts fill between sign and magnitude.

`test6()` starts another scientific-notation block for `v = 1234567890.125`. The visible part covers setup and the first precision-0, `nouppercase`, `noshowpos`, `noshowpoint` checks for classic and custom locales, expecting `1e+09` with width and alignment variants. The chunk ends immediately after constructing `ex` for the first `showpoint`/classic-locale case, before the corresponding assertions.

## State And Invariants

- `str` is reused for every output operation. Correctness depends on building `ex` from the returned iterator rather than relying on null termination or clearing the buffer.
- `ios` is intentionally reused inside each test function. Formatting flags persist until changed by manipulators, so the nested structure is part of the test contract.
- `ios.width()` is reset to zero after every complete `num_put::put` call, matching formatted-output width semantics.
- The fill character is always `'*'`; width 25 cases validate exact padding length and placement.
- `std::left` pads after the entire formatted field, `std::right` pads before it, and `std::internal` pads between sign and magnitude only when a sign is present. Without a sign, internal behaves like right alignment in the visible cases.
- Locale-sensitive decimal point replacement is validated for both fixed and scientific formats. Locale-sensitive grouping is visible for the nonzero fixed integer part in `test4()`.
- `showpoint` forces a decimal point for precision-0 fixed/scientific outputs and preserves decimal notation for zero cases.
- `showpos` affects positive values, including `+0.0` and `1234567890.125`; negative zero retains its `-` sign regardless of `showpos`.
- `uppercase` affects the scientific exponent marker (`e` vs `E`) but does not affect fixed-format digit strings.

## Dependencies

- File-level dependencies outside this chunk define `my_facet`, `my_numpunct`, typedef `F`, included headers, `cpp17_output_iterator`, and `base(iter)`.
- The tests depend on C++ standard iostream and locale behavior: `std::num_put`, `std::ios`, `std::locale`, `std::numpunct`, `std::fixed`, `std::scientific`, `std::showpos`, `std::showpoint`, `std::uppercase`, and alignment manipulators.
- The exact floating-point strings depend on the library's `num_put` implementation and its underlying floating formatting path. The file has an `XFAIL: win32-broken-printf-g-precision` marker near the top, but this chunk's fixed/scientific checks still rely on platform-consistent formatting of these selected values.
- Test assertions rely on `<cassert>` and run only when assertions are enabled in the libc++ test harness.

## Risks

- The chunk is boundary-fragile: line 6303 starts after the corresponding `f.put()` and `assert(ex == ...)`, while line 12591 ends before an assertion. A merged report must avoid treating those partial fragments as complete standalone tests.
- The nested structure is highly repetitive; manual edits can easily update one locale, width, sign, or uppercase branch while missing its parallel branch.
- Expected strings encode several rules at once: numeric rounding, sign handling, locale punctuation, grouping, field width, fill count, and alignment. A one-character change may represent a real standard-library regression rather than cosmetic output.
- `std::ios` flag state is persistent. Moving or deleting a manipulator can silently affect many following assertions.
- Grouping strings such as `1_234_567_89_0` look unusual but are intentional consequences of `my_numpunct::do_grouping() == "\1\2\3"`.
- The `char str[200]` buffer is large enough for visible expectations, including precision-60 zero strings. Any future precision expansion would need to re-check buffer capacity.
- Empty precision-16 and precision-60 blocks in `test4()` and `test5()` appear deliberate placeholders or generated omissions. Filling them in requires matching the generator/test pattern across adjacent chunks, not guessing locally.

## Unresolved Cross-Chunk References

- Lines before 6303 are needed to reconstruct the complete beginning of `test3()`, including its setup, `std::fixed(ios)`, value assignment, and the assertion block that line 6303 closes.
- File header lines before this chunk define `my_facet`, `my_numpunct`, `F`, includes, and the custom locale behavior used throughout this range.
- Lines after 12591 are needed to finish the visible `test6()` `showpoint` assertion and the rest of the scientific positive-value matrix.
- `main()` is outside this chunk, so this range alone does not show which test functions are invoked or in what order.
- Adjacent chunks are needed to compare the `%g`, `%f`, and `%e` matrices for positive zero, positive nonzero, negative zero, and positive scientific cases across the whole file.
