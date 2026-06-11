# Research: sources/babeltrace/src/cpp-common/vendor/fmt/format-inl.h

Source group: `group-000016-20b51d6dbfa6`
Grouped report: `Docs/researches/groups/group-000016-20b51d6dbfa6_research.md`

## `sources/babeltrace/src/cpp-common/vendor/fmt/format-inl.h`
- Purpose: nontrivial inline implementation unit for `fmt`; contains runtime formatting support, locale/error helpers, float-to-decimal conversion, file/console printing paths, UTF-8/UTF-16 conversion, and Unicode printability tables.
- Important symbols/configuration:
  - Assertion/error layer: `assert_fail`, `report_error`, `format_error_code`, `format_system_error`, `report_system_error`, `vsystem_error`.
  - Locale plumbing: fallback `detail::locale`/`numpunct` when `FMT_USE_LOCALE` is off; `locale_ref::get`, `thousands_sep_impl`, `decimal_point_impl`, `write_loc`, `format_facet`.
  - Formatting core: `vformat`, `detail::vformat_to(buffer<char>&, string_view, format_args, locale_ref)`.
  - Dragonbox float formatting backend in `detail::dragonbox`: cached powers, integer/divisibility helpers, `remove_trailing_zeros`, `shorter_interval_case`, `to_decimal(float|double)`.
  - Big integer formatter specialization: `formatter<detail::bigint>`.
  - Encoding/console output: `utf8_to_utf16`, Windows `write_console`, `vprint_mojibake`, `detail::print`.
  - FILE abstraction/perf path: `file_base`, `glibc_file`, `apple_file`, `fallback_file`, `file_print_buffer`, `has_flockfile`, `get_file`.
  - Public print helpers: `vprint_buffered`, `vprint`, `vprintln`.
  - Unicode classification: generated `detail::is_printable(uint32_t)` tables/ranges.
- Dependencies: includes standard headers conditionally, depends heavily on declarations/macros from `format.h`, and conditionally on libc internals (`FILE` layout), Windows console APIs, locale facets, and compiler/platform macros like `_WIN32`, `FMT_USE_LOCALE`, `FMT_USE_FULL_CACHE_DRAGONBOX`, `FMT_USE_FALLBACK_FILE`.
- Integration role: primary implementation backend for the header API; `format.cc` explicitly instantiates pieces from here, and most public `fmt` runtime behaviors visible in this subset terminate in code from this file.
- Risks:
  - Platform-specific `FILE` wrappers reach into libc internals (`_IO_*`, `_p`, `_w`, flags); efficient but ABI-fragile across libc variants/versions.
  - Dragonbox cache tables are large and correctness-critical; subtle arithmetic bugs would affect all float formatting.
  - Windows printing has split Unicode/non-Unicode paths, so behavior differs by terminal/file descriptor type.
  - Generated Unicode printability tables are opaque and difficult to audit manually.
  - Locale-off fallback hardcodes grouping/decimal defaults, which may differ from user expectations.
- Study notes: treat this as several subsystems, not one file. A good order is: `vformat_to` dispatch, print/file buffering, Dragonbox `to_decimal`, then locale/error helpers, then Unicode utilities.
