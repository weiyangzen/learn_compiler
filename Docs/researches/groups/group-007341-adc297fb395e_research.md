## `sources/lttng-tools/src/vendor/fmt/compile.h`
Purpose: header-only compile-time format-string compilation layer for vendored `{fmt}`. It turns string literals into typed formatting AST fragments so common formatting paths can avoid runtime parsing.

Important symbols/configuration:
`fmt::compiled_string` is the marker base for compile-time strings.
`FMT_COMPILE(s)` expands to `FMT_STRING_IMPL(..., fmt::compiled_string, explicit)` when `constexpr if` and return type deduction are available, otherwise falls back to `FMT_STRING(s)`.
`detail::compile`, `compile_format_string`, `parse_replacement_field_then_tail`, and `parse_specs` build a constexpr representation from text, fields, named fields, and spec-bearing fields.
Representation nodes include `text`, `code_unit`, `field`, `runtime_named_field`, `spec_field`, and `concat`.
Public compiled-format entrypoints are overloads of `format`, `format_to`, `format_to_n`, `formatted_size`, and `print`.
`FMT_USE_NONTYPE_TEMPLATE_ARGS` enables `_cf` user-defined literals via `udl_compiled_string`.

Dependencies:
Includes `format.h` and relies on many internal fmt types/macros: `basic_string_view`, `formatter`, `compile_parse_context`, `arg_ref`, `named_arg` traits, `format_error`, `memory_buffer`, `counting_iterator`, and `write`.
Requires modern C++ feature macros for the actual compile-time compiler path.

Integration role:
This is the bridge between literal format strings and the normal formatting engine. If compile-time analysis succeeds, formatting dispatches directly to generated node types; if not, it falls back to runtime `fmt::format` / `fmt::format_to`. That preserves compatibility while optimizing known-safe patterns.

Risks:
The code enforces manual vs automatic index consistency with `static_assert`; malformed literals fail at compile time, which is good for safety but can make diagnostics harder in downstream builds.
Named arguments with specs may degrade to `unknown_format()` because type info is unavailable for spec parsing, forcing runtime parsing.
Behavior is highly feature-macro-sensitive, so toolchain differences can silently change from compiled to runtime formatting.

Study notes:
Trace `FMT_COMPILE` -> `detail::compile` -> `compile_format_string` to understand the AST shape.
Pay attention to `runtime_named_field`: it exists specifically because compile-time lookup is not always possible.
The fast path for `"{}"` in `format(const S&, Args&&...)` is a small binary-size/perf special case worth remembering.

## `sources/lttng-tools/src/vendor/fmt/core.h`
Purpose: compatibility shim. It preserves older include paths while redirecting users to the full `format.h` API.

Important symbols/configuration:
No symbols of its own; only a comment warning that the file may be removed in future versions and a single `#include "format.h"`.

Dependencies:
Entirely depends on `format.h`.

Integration role:
Lets existing code include `fmt/core.h` without source changes, even though this vendored version wants consumers to prefer `fmt/base.h` or `fmt/format.h`.

Risks:
Because it is intentionally thin, any expectation that `core.h` is a minimal dependency boundary is false in this vendor copy: it drags in full `format.h`.
Future upstream removal is called out explicitly, so this path is a maintenance compatibility layer, not a stable design center.

Study notes:
Treat this as include-compatibility only; there is no implementation logic here.

## `sources/lttng-tools/src/vendor/fmt/fmt.cc`
Purpose: C++20 module interface unit for `{fmt}`. It packages the vendored library as `export module fmt;` and pulls the normal headers and implementation sources into module form.

Important symbols/configuration:
Uses a global module fragment to include system headers before `export module fmt;`.
Defines `FMT_EXPORT`, `FMT_BEGIN_EXPORT`, and `FMT_END_EXPORT` for module export semantics.
`FMT_ATTACH_TO_GLOBAL_MODULE` allows declarations to be detached from the named module for mixed import/include builds with traditional symbol mangling.
`FMT_OS` defaults to `1` and gates inclusion of `fmt/os.h` plus `os.cc`.
After exporting headers, it includes `format.cc` and optionally `os.cc`; on non-GCC it uses `module :private;`.

Dependencies:
Directly aggregates the entire vendored public surface: `args.h`, `chrono.h`, `color.h`, `compile.h`, `format.h`, `os.h`, `ostream.h`, `printf.h`, `ranges.h`, `std.h`, `xchar.h`.
Heavy standard library dependency set is visible, with platform-specific branches for Windows, Apple/FreeBSD, POSIX I/O, and optional `import std`.

Integration role:
This file is the module-packaging entrypoint. It turns a header/implementation library into an importable module while still supporting legacy linkage modes via `FMT_ATTACH_TO_GLOBAL_MODULE`.

Risks:
Build behavior depends heavily on compiler/module support and macros like `FMT_IMPORT_STD`, `FMT_ATTACH_TO_GLOBAL_MODULE`, and `FMT_OS`.
Including implementation `.cc` files from inside the module means ODR/build-system assumptions differ from traditional separately compiled translation units.
Platform header branching is broad; portability issues here will surface at build-system and ABI boundaries, not at the formatting API layer.

Study notes:
Read this as packaging glue, not algorithmic code.
The interesting design choice is dual-mode support: named module export plus optional traditional-library semantics in the same source.

## `sources/lttng-tools/src/vendor/fmt/format-inl.h`
Purpose: large inline implementation body for core `{fmt}` runtime behavior. It contains error handling, locale-aware numeric formatting helpers, float-to-decimal conversion, UTF-8/UTF-16 conversion, buffered printing, platform console handling, and Unicode printable classification.

Important symbols/configuration:
Error/reporting path: `assert_fail`, `format_error_code`, `report_error`, `fwrite_fully`, `format_system_error`, `report_system_error`, `vformat`.
Locale path: `locale_ref` methods, `thousands_sep_impl`, `decimal_point_impl`, `write_loc`, `format_facet`.
Float formatting path: `detail::dragonbox` namespace with `cache_accessor<float>`, `cache_accessor<double>`, cached power tables, `remove_trailing_zeros`, `shorter_interval_case`, and `to_decimal`.
Formatting specialization: `formatter<detail::bigint>`.
Encoding/path printing: `utf8_to_utf16`, `write_console`, `print`, `vprint_buffered`, `vprint`, `vprintln`.
File-buffer internals: `file_base`, `glibc_file`, `apple_file`, `fallback_file`, `file_print_buffer`, `has_flockfile`, `get_file`.
Unicode classification: generated `is_printable(uint32_t)` tables and helpers.
Configuration switches include `FMT_STATIC_THOUSANDS_SEPARATOR`, `_WIN32`, `FMT_USE_WRITE_CONSOLE`, `FMT_USE_FALLBACK_FILE`, and `FMT_MODULE`.

Dependencies:
Includes `format.h`; relies on fmt core abstractions like `buffer`, `appender`, `memory_buffer`, `format_args`, `format_specs`, `loc_value`, `basic_fp`, `uint128_fallback`, and many numeric utilities/macros.
Uses substantial libc/platform internals, including private-ish `FILE` structure fields on glibc and Apple libc.

Integration role:
This is the main implementation payload behind the public API. `format.cc` later provides explicit instantiations for pieces declared here. It also supplies OS-facing print behavior and numeric conversion machinery that strongly affects output correctness and performance.

Risks:
ABI and portability sensitivity are high around `glibc_file`/`apple_file`, which access libc-specific `FILE` internals; the fallback path exists precisely because those layouts are nonportable.
Dragonbox tables and arithmetic are performance-critical and correctness-critical; even small edits can silently break float rendering.
Windows console output has divergent Unicode/non-Unicode paths, so behavior can differ across terminal types.
The generated `is_printable` tables are opaque and hard to audit manually; regeneration provenance matters.

Study notes:
Split study into subsystems: error/locale, Dragonbox float conversion, file/console printing, Unicode helpers.
For floating-point behavior, the key entry is `dragonbox::to_decimal`; most of the surrounding tables exist to support that one conversion path.
For I/O behavior, compare `vprint_buffered` and `vprint` to see when the library bypasses direct `FILE` buffering optimizations.

## `sources/lttng-tools/src/vendor/fmt/format.cc`
Purpose: compiled implementation unit that pulls in `format-inl.h` and emits selected explicit template instantiations for exported/runtime-used pieces.

Important symbols/configuration:
Explicit instantiations for `dragonbox::to_decimal(float)` and `dragonbox::to_decimal(double)`.
When `FMT_STATIC_THOUSANDS_SEPARATOR` is not set, explicitly instantiates `locale_ref` construction/get for `std::locale`.
Explicit char/wchar_t instantiations for `thousands_sep_impl`, `decimal_point_impl`, and `buffer<...>::append`.
Explicitly instantiates `vformat_to(buffer<char>&, string_view, vformat_args<>::type, locale_ref)`.

Dependencies:
Entirely depends on `format-inl.h` for definitions and on the template bodies in that header.

Integration role:
This file is the ABI/materialization point for selected templates so downstream users do not instantiate everything themselves. It helps centralize code generation for common character types and float conversion logic.

Risks:
The exported ABI depends on exactly which explicit instantiations are present here; changing this set can affect code size, linkage, and symbol availability.
Locale-related instantiations are conditional on `FMT_STATIC_THOUSANDS_SEPARATOR`, so build flags alter binary surface and behavior.

Study notes:
This is the clearest file for identifying what the vendored library expects to precompile and expose at link time.
Pair it with `format-inl.h` to distinguish declaration-heavy inline implementation from the concrete emitted instantiations.
