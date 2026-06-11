## `sources/babeltrace/src/cpp-common/vendor/fmt/color.h`
- Purpose: ANSI styling extension for bundled `fmt`; adds typed colors, emphasis flags, style composition, and styled formatting/printing helpers on top of `format.h`.
- Important symbols/configuration:
  - `enum class color`: large RGB named-color table encoded as `uint32_t`.
  - `enum class terminal_color`: 8/16-color terminal palette using ANSI numeric codes.
  - `enum class emphasis`: bitmask-style text attributes (`bold`, `underline`, `reverse`, etc.).
  - `struct rgb`: converts from channels, raw hex, or `color`.
  - `detail::color_type`: 26-bit packed discriminator/value for RGB vs terminal color.
  - `class text_style`: 64-bit packed foreground/background/emphasis state; `operator|=` rejects incompatible terminal-color merges via overflow-bit trick.
  - `fg(...)`, `bg(...)`, `styled(...)`, `print(...)`, `format(...)`, `format_to(...)`: public styling entry points.
  - `detail::ansi_color_escape`: builds actual escape sequences for RGB, terminal colors, and emphasis.
- Dependencies: directly depends on `format.h` types/macros such as `buffer`, `memory_buffer`, `basic_format_args`, `formatter`, `string_view`, `report_error`, `FMT_STRING`, and iterator helpers in `detail`.
- Integration role: header-only adapter that lets higher-level fmt APIs emit ANSI-decorated text without changing core formatting semantics; used both for whole-message styling and per-argument styling via `styled_arg`.
- Risks:
  - Emits raw ANSI escapes unconditionally; no terminal capability detection here.
  - `text_style` merge semantics are subtle; combining terminal colors with other colors throws.
  - `ansi_color_escape` detects background mode by comparing `esc` against a specific literal, which is compact but brittle if call sites change.
  - Reset is appended whenever non-default style is used, so truncated writes could leave terminal state inconsistent.
- Study notes: understand `text_style` bit layout first, then `detail::vformat_to`, then `formatter<styled_arg<...>>`; those three pieces explain almost all control flow.

## `sources/babeltrace/src/cpp-common/vendor/fmt/compile.h`
- Purpose: compile-time format-string compilation layer for `fmt`, turning eligible literals into small formatter objects and bypassing runtime parsing.
- Important symbols/configuration:
  - `compiled_string`, `is_compiled_string`.
  - `FMT_COMPILE(s)`: expands to compile-time compiled string only when `constexpr if` and return-type deduction are available; otherwise falls back to `FMT_STRING`.
  - `operator""_cf`: C++20 literal path gated by `FMT_USE_NONTYPE_TEMPLATE_ARGS`.
  - `detail::type_list`, `get<N>`, `get_type`, `get_arg_index_by_name(...)`: template metaprogramming support for argument lookup.
  - Compiled AST node types: `text`, `code_unit`, `field`, `runtime_named_field`, `spec_field`, `concat`, `unknown_format`.
  - Parser/compiler path: `compile_format_string`, `parse_tail`, `parse_specs`, `parse_arg_id`, `parse_replacement_field_then_tail`.
  - Public compiled entry points: overloads of `format`, `format_to`, `format_to_n`, `formatted_size`, `print`, `static_format_result`, `FMT_STATIC_FORMAT`.
- Dependencies: built on `format.h` parsing and formatting primitives such as `formatter<T>`, `compile_parse_context`, `basic_format_context`, `basic_string_view`, named-arg traits, `make_format_args`, `format_error`, and buffer helpers.
- Integration role: performance-oriented front-end sitting above ordinary `fmt::format`; when compile-time analysis succeeds it emits direct formatting code, otherwise explicitly falls back to runtime formatting for unsupported constructs.
- Risks:
  - Heavy template recursion and constexpr parsing can increase compile times and diagnostics complexity.
  - Unsupported named-arg-with-spec cases intentionally degrade to `unknown_format`, so performance depends on format-string shape.
  - Manual/automatic indexing transitions are guarded by `static_assert`; call sites can fail compilation instead of falling back.
  - Some branches depend on feature-test macros, so behavior differs by compiler/language mode.
- Study notes: read the node types first, then `compile_format_string`, then the public `format(const S&, ...)` overload that selects compiled vs fallback behavior.

## `sources/babeltrace/src/cpp-common/vendor/fmt/core.h`
- Purpose: compatibility shim; preserves older include path while redirecting users to `format.h`.
- Important symbols/configuration: no new symbols; file only includes `format.h` and comments that `core.h` may be removed in future.
- Dependencies: `format.h` only.
- Integration role: source-compatibility layer for consumers expecting `fmt/core.h` in this vendored snapshot.
- Risks:
  - Provides no isolation from `format.h`; any ABI/API changes in `format.h` still flow through.
  - Comment signals future removal upstream, so downstream code should not treat this include path as stable.
- Study notes: negligible implementation value; useful mainly as a packaging/compatibility marker.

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
