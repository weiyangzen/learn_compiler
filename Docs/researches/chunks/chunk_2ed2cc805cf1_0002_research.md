# Chunk Research: chunk_2ed2cc805cf1_0002

Source path: `sources/llvm-project/libcxx/test/std/localization/locale.categories/category.numeric/locale.nm.put/facet.num.put.members/put_long_double.pass.cpp`

Line range: 6316-12651

## Scope

This chunk is a middle slice of a generated-style libc++ conformance test for `std::num_put<char, cpp17_output_iterator<char*>>::put(..., long double)`. It starts inside `test3`, covers all of `test4` and `test5`, and ends inside `test6`.

The visible test code repeatedly configures a `std::ios` object, calls `my_facet::put` through a `cpp17_output_iterator<char*>`, constructs the emitted `std::string` from `str` and `base(iter)`, and asserts both the exact output text and the mandatory reset of `ios.width()` to `0`.

## APIs Exercised

- `std::num_put<char, cpp17_output_iterator<char*>>::put(iter_type, ios_base&, char, long double)` through the local derived facet `my_facet`.
- `cpp17_output_iterator<char*>` and `base(iter)` from libc++ test support, used to verify output through a C++17 output iterator instead of a raw stream buffer.
- `std::ios` formatting state manipulators:
  - `ios.precision(...)`
  - `std::nouppercase` / `std::uppercase`
  - `std::noshowpos` / `std::showpos`
  - `std::noshowpoint` / `std::showpoint`
  - `std::left`, `std::right`, `std::internal`
  - `std::fixed` at the start of `test6`
- Locale APIs:
  - `std::locale::classic()` for `lc`
  - `std::locale(lc, new my_numpunct)` for `lg`, whose definition is outside this chunk and changes decimal point to `;`, thousands separator to `_`, and grouping to `"\1\2\3"`.
  - `ios.imbue(lc)` and `ios.imbue(lg)` before each group of assertions.
- C library dependency via `std::snprintf` in `test4` and `test5` to determine platform spelling/sign behavior for infinity and NaN.
- Floating values under test:
  - Tail of `test3`: `1234567890.125L` formatting under `%g`-like default floating behavior.
  - `test4`: `-INFINITY`.
  - `test5`: `std::nan("")`.
  - Start of `test6`: `+0.0L` under fixed `%f` behavior.

## Control Flow

The chunk is almost entirely nested exhaustive test matrix code. Each matrix layer changes one stream formatting dimension and then repeats the same four width/alignment checks.

Visible `test3` tail:

- Continues the `%g`/defaultfloat matrix for `1234567890.125`.
- Exercises precisions `1`, `6`, `16`, and `60` in this chunk, with the chunk beginning inside the preceding precision block.
- For each precision it covers uppercase and lowercase exponent spelling, showpos/noshowpos, showpoint/noshowpoint, classic/custom locale, and width/alignment.
- At high precision it verifies both scientific notation and non-scientific decimal output, including custom grouped output such as `1_234_567_89_0;125...`.
- `test3` closes near line 8918.

`test4`:

- Defines `inf` from `std::snprintf(str, sizeof(str), "%f", INFINITY)` so the expected lowercase infinity spelling follows the underlying C library.
- Tests `long double v = -INFINITY` with default `%g`-style formatting only.
- Runs full precision blocks for `0`, `1`, and `6`; `precision(16)` and `precision(60)` are present as empty blocks.
- Checks lowercase output against `"-" + inf` and uppercase output against `"-INF"`.
- Verifies that `showpos` does not add a plus sign to a negative infinity, while `internal` alignment places fill characters after the negative sign.
- Locale `lg` should not affect infinity text.

`test5`:

- Computes `nan`, `NaN`, and optional `pnan_sign` using `std::snprintf` with `%f`, `%F`, and `%+f`.
- Builds `nan_padding25` and `pnan_padding25` dynamically because NaN spelling and whether `%+f` emits `+nan` are C-library-dependent.
- Tests `long double v = std::nan("")` with default `%g`-style formatting.
- Runs a full precision `0` matrix; the precision `1`, `6`, `16`, and `60` blocks are intentionally empty.
- Verifies lowercase and uppercase NaN spelling, optional plus sign under `showpos`, width 25 padding, and `internal` placement when a plus sign exists.
- Locale `lg` should not affect NaN text.

Visible `test6` opening:

- Starts a new test for `long double v = +0.0L`.
- Sets `std::fixed(ios)`, making this a `%f`-style formatting matrix.
- Covers complete precision `0` and `1` blocks and begins precision `6`.
- Repeats uppercase/lowercase, showpos/noshowpos, showpoint/noshowpoint, classic/custom locale, and width/alignment checks.
- For precision `0`, `showpoint` controls whether `0` becomes `0.` or `0;` in the custom locale.
- For precision `1` and the visible start of precision `6`, fractional zeros are emitted, with custom locale decimal `;`.

## State and Invariants

- `char str[200]` is reused for every formatting call. The test relies on the iterator end returned by `f.put` rather than null termination.
- `std::ios ios(0)` is reused within each value block, so each nested manipulator mutates persistent stream state. The test structure deliberately sets all relevant flags before each assertion group.
- `ios.width(25)` is set before padded cases. After every `put`, `assert(ios.width() == 0)` verifies the `num_put` postcondition that width is consumed.
- Fill character is always `'*'`.
- Alignment expectations:
  - `left`: fill after the formatted representation.
  - `right`: fill before the full representation.
  - `internal`: same as right for unsigned/non-signed text; for signed values, fill appears after the sign and before the magnitude/text.
- `uppercase` changes exponent marker and uppercase infinity/NaN expectations where applicable.
- `showpoint` affects finite decimal output, but does not affect infinity/NaN output.
- `showpos` adds `+` for positive finite values and may add `+` for NaN depending on the C library; it does not alter negative infinity.
- Custom `my_numpunct` affects finite numeric decimal point and grouping, but not infinity/NaN spellings.

## Dependencies

- Depends on declarations and helper types before this chunk: includes, typedef `F`, `my_facet`, `my_numpunct`, and libc++ test helpers from `test_iterators.h`.
- Depends on `<cmath>` macros/functions `INFINITY` and `std::nan`.
- Depends on C library printf behavior for infinity/NaN spelling. The file has an XFAIL for a known Windows printf precision issue outside this chunk's local logic.
- Depends on surrounding test harness calling `test3`, `test4`, `test5`, and `test6` from `main`, which is outside this chunk.
- Depends on source chunks before and after this one for balanced scopes: the chunk begins mid-`test3` and ends mid-`test6`.

## Risks and Edge Cases

- The assertions are brittle by design: any libc++ formatting change, C library spelling difference not accounted for by `snprintf`, or locale grouping bug will fail exact string comparisons.
- `str[200]` is large enough for visible outputs, but high-precision `test3` cases generate long strings and depend on this fixed buffer remaining sufficient.
- Dynamic NaN handling in `test5` accounts for optional plus sign but assumes padding can be computed from `nan.length()` and optional sign length; unusual C libraries with wider NaN spellings could change padding expectations.
- Empty precision blocks in `test4` and `test5` are intentional-looking generated structure; a reader should not assume missing assertions are accidental without checking adjacent chunks or generator history.
- Because the chunk starts and ends inside nested blocks, local structural edits would be high risk unless coordinated with adjacent ranges.

## Unresolved Cross-Chunk References

- The beginning of `test3`, including setup for `v = 1234567890.125`, `%g` mode setup, and earlier precision cases, is in the previous chunk.
- Definitions of `my_facet`, `my_numpunct`, typedef `F`, and helper includes are outside this chunk.
- The remainder of `test6`, including completion of precision `6` and later fixed-format precision cases, is in the next chunk.
- `main` and any conditional calls or platform-specific gating are outside this chunk.
