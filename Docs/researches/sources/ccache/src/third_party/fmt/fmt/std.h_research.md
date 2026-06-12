# Research: sources/ccache/src/third_party/fmt/fmt/std.h

## Purpose

This header extends the vendored `fmt` core with formatter support for standard-library types. It centralizes optional integrations for filesystem paths, bitsets, optionals, expected values, variants, source locations, error codes, RTTI-backed type names, exceptions, atomics, complex numbers, reference wrappers, and ostream-formattable library types.

## Important APIs and Data Structures

- The header’s primary data model is a collection of `formatter<...>` specializations layered on top of `format.h` and `ostream.h`.
- Filesystem support is built around `detail::get_path_string`, `detail::write_escaped_path`, the helper `fmt::path` wrapper, and `formatter<std::filesystem::path, Char>`, which supports optional debug escaping (`?`) and generic path formatting (`g`).
- Optional/expected/variant support relies on `detail::write_escaped_alternative`, `detail::is_variant_like_`, and `detail::is_variant_formattable` to constrain formatting to types whose contained alternatives are themselves formattable.
- RTTI-facing helpers include `detail::write_demangled_name` and `formatter<std::type_info>`, plus the exception formatter that can optionally prefix demangled type names with the `t` specifier.
- Other notable specializations include `formatter<std::bitset<N>, Char>`, `formatter<std::thread::id, Char>`, `formatter<std::error_code>`, `formatter<std::complex<T>, Char>`, `formatter<std::atomic<T>, Char>`, `formatter<std::atomic_flag, Char>`, and `formatter<std::reference_wrapper<T>, Char>`.
- Trait helpers such as `has_flip`, `is_bit_reference_like`, `has_format_as`, and `has_format_as_member` prevent ambiguous or invalid formatter matches, especially for proxy bit references and `reference_wrapper`.

## Control Flow

1. The header first includes the core formatting engine and ostream adapter, then conditionally includes standard-library headers depending on C++ version and header availability.
2. Feature-detection macros (`FMT_CPP_LIB_FILESYSTEM`, `FMT_CPP_LIB_VARIANT`, `__cpp_lib_optional`, `__cpp_lib_expected`, `__cpp_lib_source_location`) gate which formatter specializations are compiled.
3. Each specialization follows the normal `fmt` contract: `parse(...)` captures any local specifiers, and `format(...)` writes either directly to the context output iterator or through a temporary `basic_memory_buffer` when padding or escaping requires a staged representation.
4. Filesystem paths parse alignment and width, optionally switch to generic path form with `g`, and optionally escape the path with `?` before delegating to `detail::write`.
5. `std::optional` and `std::expected` wrap contained values in textual envelopes such as `optional(...)`, `expected(...)`, `unexpected(...)`, or `none`, using the underlying formatter or escaped-alternative writer for the payload.
6. `std::variant` formatting emits `variant(...)` and dispatches through `std::visit`; it explicitly catches `std::bad_variant_access` to report `valueless by exception`.
7. `std::error_code`, `std::complex`, and exception formatting each maintain custom parse state because they support local switches (`?`, `s`, `t`) or multi-part rendering rules that differ from plain scalar formatting.

## Dependencies

- Depends directly on `format.h` for the formatter contract, parse and format contexts, output helpers, escaping utilities, numeric writers, and dynamic spec handling.
- Depends directly on `ostream.h` for `basic_ostream_formatter`, which is reused for ostream-based types such as `std::thread::id`.
- Conditionally depends on many standard headers: `<filesystem>`, `<variant>`, `<optional>`, `<expected>`, `<source_location>`, `<bitset>`, `<complex>`, `<exception>`, `<functional>`, `<memory>`, `<thread>`, `<atomic>`, and `<typeinfo>`.
- On libstdc++-style platforms it optionally uses `<cxxabi.h>` and `abi::__cxa_demangle` to produce demangled RTTI names; otherwise it falls back to less refined compiler-specific or raw `type_info::name()` output.

## Integration Points

- This file is the standard-library adaptation layer that lets downstream code use `fmt::format` directly on many STL types without providing project-local formatter specializations.
- The `fmt::path` helper offers a higher-level integration point for filesystem display strings, separating display-oriented path formatting from direct `std::filesystem::path` API calls.
- Exception and `std::type_info` formatting integrate RTTI output into diagnostics and logging pipelines, especially when callers opt into type-name prefixes.
- The header bridges to `ostream.h` instead of reimplementing stream semantics, which keeps formatting for types like `std::thread::id` aligned with whatever `operator<<` the standard library exposes.

## Risks

- Behavior varies materially with language mode and library availability. A build with C++17 but without `<expected>`, for example, exposes a different formatter set than a C++23 build.
- Some formatting is intentionally lossy or policy-driven: filesystem paths may convert wide native paths to UTF-8 with replacement on errors, and demangled type names are normalized heuristically to strip inline namespace noise.
- `std::variant` and `std::expected` support is constrained by the formattability of all contained types. A single non-formattable alternative disables the specialization through SFINAE, which can produce surprising compile errors upstream.
- The exception formatter’s `t` specifier only includes a type name when RTTI is enabled; otherwise the same format string silently degrades to message-only output.
- `std::complex` formatting has careful special handling for sign insertion, NaN/infinity spacing, and outer width versus inner numeric width. That logic is easy to regress if touched casually.

## Test and Build Signals

- The include structure and macro guards make this file strongly configuration-sensitive; test matrices should vary C++ standard level, RTTI availability, filesystem support, and whether `<optional>`, `<variant>`, `<expected>`, and `<source_location>` are present.
- Clear runtime output signatures exist for many formatters: `none`, `optional(...)`, `expected(...)`, `unexpected(...)`, `variant(...)`, `monostate`, `category:value` or `message` for `std::error_code`, and `file:line:column: function` for `std::source_location`.
- The `std::variant` formatter has an explicit exceptional signal path, producing `valueless by exception` when visiting a valueless variant.
- Successful build integration is indicated by template selection working without ambiguity for proxy bit references, atomics, exceptions, and `reference_wrapper`, all of which use SFINAE gates to avoid bad matches.
