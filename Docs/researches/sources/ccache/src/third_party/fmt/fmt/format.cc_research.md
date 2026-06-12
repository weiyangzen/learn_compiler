# Research: sources/ccache/src/third_party/fmt/fmt/format.cc

## Purpose
This file is the compiled entry point for the bundled fmt library. It pulls in the implementation header and emits explicit template instantiations so common fmt functionality has concrete symbols in the static library.

## Important APIs/Data Structures
- Includes `fmt/format-inl.h`, which brings in the implementation body.
- Explicit instantiations provided here:
  - `locale_ref::locale_ref(const std::locale&)`
  - `locale_ref::get<std::locale>()`
  - `detail::dragonbox::to_decimal(float)`
  - `detail::dragonbox::to_decimal(double)`
  - `detail::thousands_sep_impl(locale_ref)` for `char` and `wchar_t`
  - `detail::decimal_point_impl(locale_ref)` for `char` and `wchar_t`
  - deprecated `buffer<char>::append` and `buffer<wchar_t>::append`

## Control Flow
There is effectively no runtime control flow authored in this file. Its role is compile/link orchestration:
1. Include the implementation definitions.
2. Emit specific template instantiations guarded by `FMT_USE_LOCALE` where relevant.
3. Leave runtime behavior to the code defined in `format-inl.h`.

## Dependencies
- Depends directly on `fmt/format-inl.h`.
- Locale-related instantiations depend on `FMT_USE_LOCALE`.
- The target that compiles this file is `dep_fmt` from the adjacent CMake file.

## Integration Points
- This file is the only translation unit compiled into `dep_fmt`, so it is the library’s link-time anchor.
- It ensures symbols needed by public headers are available without forcing consumers into header-only mode.
- Explicit Dragonbox instantiations connect floating-point public formatting calls to concrete compiled implementations.
- Deprecated buffer append instantiations preserve older API compatibility at link time.

## Risks
- Because explicit instantiations centralize symbol emission, mismatched feature macros between this translation unit and consuming code can produce link or ABI problems.
- The file is intentionally thin, so most maintenance mistakes here are build-configuration mistakes rather than algorithmic ones.
- Locale-gated instantiations mean locale-enabled and locale-disabled builds expose different symbol sets.

## Test/Build Signals
- Successful linking against `dep_fmt` is the primary signal this file provides.
- The file confirms the repository is using compiled fmt mode rather than relying solely on header-only inclusion.
- Locale, float formatting, and deprecated append APIs are the main symbol families this translation unit promises to export.
