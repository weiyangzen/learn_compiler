# Research: sources/babeltrace/src/cpp-common/vendor/fmt/format.cc

Source group: `group-000016-20b51d6dbfa6`
Grouped report: `Docs/researches/groups/group-000016-20b51d6dbfa6_research.md`

## `sources/babeltrace/src/cpp-common/vendor/fmt/format.cc`
- Purpose: out-of-line instantiation unit for selected `fmt` templates/functions declared in `format-inl.h`; helps centralize code generation and symbol export.
- Important symbols/configuration:
  - Includes only `format-inl.h`.
  - Under `FMT_USE_LOCALE`, explicitly instantiates deprecated `locale_ref` constructor/getter for `std::locale`.
  - Explicit template instantiations for `detail::dragonbox::to_decimal(float)` and `to_decimal(double)`.
  - Explicit instantiations for `thousands_sep_impl` and `decimal_point_impl` for `char` and `wchar_t`.
  - Deprecated explicit instantiations for `buffer<char>::append` and `buffer<wchar_t>::append`.
- Dependencies: entirely depends on declarations/definitions from `format-inl.h` and export macros like `FMT_API`.
- Integration role: reduces duplicate template emission across translation units and provides exported symbols for consumers linking the non-header-only fmt build.
- Risks:
  - Instantiation list is narrow and hand-maintained; mismatches with declarations or macro configuration can cause link inconsistencies.
  - Locale-related instantiations are conditionally compiled, so ABI surface changes with `FMT_USE_LOCALE`.
- Study notes: this file is best read as build/linkage glue, not algorithmic logic; pair it with the corresponding definitions in `format-inl.h`.
