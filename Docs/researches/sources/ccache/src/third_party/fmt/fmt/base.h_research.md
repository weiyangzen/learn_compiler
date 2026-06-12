# Research: sources/ccache/src/third_party/fmt/fmt/base.h

## Purpose
This header is the main public base API for fmt’s char/UTF-8 formatting layer. It defines configuration macros, portability shims, format-string parsing types, argument packaging, and the public formatting/printing entry points that compiled code can call.

## Important APIs/Data Structures
- Build/configuration macros and ABI surface:
  - `FMT_VERSION 120000`
  - compiler/stdlib detection macros
  - `FMT_CONSTEXPR`, `FMT_CONSTEVAL`, `FMT_API`, `FMT_INLINE`, `FMT_EXPORT`
- Core public value types:
  - `basic_string_view<Char>` / `string_view`
  - `parse_context<Char>`
  - `locale_ref`
  - `basic_format_arg<Context>` and `basic_format_args<Context>`
  - `context`
  - `runtime_format_string<>`
  - `fstring<T...>` / `format_string<T...>`
  - `format_to_n_result` and `format_to_result`
- Public APIs visible in this file:
  - `report_error`
  - `make_format_args`
  - `arg`
  - `vformat_to`, `format_to`, `vformat_to_n`, `format_to_n`
  - `formatted_size`
  - `vprint`, `vprintln`, `vprint_buffered`, `print`, `println`
- Supporting format-spec structures:
  - `presentation_type`
  - `align`, `sign`, `arg_id_kind`
  - `basic_specs` and `format_specs`

## Control Flow
- Configuration flow happens first: preprocessor feature detection establishes constexpr, exception, visibility, locale, and inlining behavior before any types are declared.
- Format parsing flow is represented by `parse_context`, which tracks the current slice of the format string and enforces either automatic or manual argument indexing.
- Argument flow uses `basic_format_args`:
  - small argument sets can be packed into a descriptor plus compact value array
  - larger sets fall back to an unpacked array of `basic_format_arg`
  - named arguments are resolved by scanning the stored named-argument table
- Public formatting flow is layered:
  1. `format_string<T...>` performs compile-time validation when possible.
  2. `make_format_args` or `vargs<T...>` packages references to runtime arguments.
  3. `vformat_to`/`format_to` route output through `detail::vformat_to`.
  4. `print`/`println` choose buffered or direct runtime print helpers.
- Error flow is centralized through `report_error`, which is used by parsing and output APIs to reject invalid format strings, bad dynamic specs, missing arguments, or truncated fixed-buffer output.

## Dependencies
- Includes C and C++ standard headers for traits, limits, `FILE`, and memory comparison.
- Depends on `format.h` only in the `FMT_HEADER_ONLY` compatibility path at the bottom of the file.
- Relies on many `detail::...` facilities declared in this header and, for implementation, on compiled support in fmt’s other files.

## Integration Points
- This is the main public header consumers use when they need fmt’s formatting APIs without directly targeting the compatibility shim in `core.h`.
- The `FMT_API` declarations are the contract satisfied by the compiled `format.cc` translation unit.
- `context`, `basic_format_args`, and `format_string` are the bridge between user-facing templates and the runtime formatter implementation.
- `locale_ref` provides a type-erased locale hook without forcing every consumer to include `<locale>`.

## Risks
- `make_format_args(T&... args)` stores references, and the file itself warns against persisting `format_args` from temporaries; lifetime misuse is an explicit hazard.
- Heavy macro configuration means builds compiled with different feature macros may diverge in ABI or behavior.
- Compile-time format checking via `fstring` and `parse_format_string` is powerful but template-heavy, so it can increase compile cost and error complexity.
- Fixed-buffer APIs surface truncation through `report_error`, which can surprise callers expecting silent clipping.
- This header mixes public API and low-level portability logic, so small edits can affect many platforms at once.

## Test/Build Signals
- The version is explicitly pinned to fmt `12.0.0` via `FMT_VERSION 120000`.
- The header exposes both runtime and compile-time format validation paths, implying coverage should include both consteval-checked format strings and `runtime(...)` usage.
- Conditional APIs around locale, exceptions, Unicode, and Windows/shared-library export macros indicate platform-matrix build coverage is important.
- `FMT_HEADER_ONLY` support is still present, but the adjacent CMake file builds fmt as a compiled library in this repository.
