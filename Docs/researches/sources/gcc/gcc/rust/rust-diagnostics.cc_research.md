# Research: sources/gcc/gcc/rust/rust-diagnostics.cc

## Purpose
Implements the Rust frontend diagnostic bridge on top of GCC's error, warning, inform, fatal, and internal-error machinery. It expands Rust/GCC-specific format extensions, adds Rust error-code metadata, and provides constructors for the frontend `Rust::Error` value type.

## Important APIs/data structures
- Formatting helpers:
  - `mformat_value()`
  - `expand_format(const char*)`
  - `expand_message(const char*, va_list)`
- Quote-cache state: `cached_open_quote`, `cached_close_quote`.
- Frontend/back-end bridges:
  - `rust_be_internal_error_at`, `rust_internal_error_at`
  - `rust_be_error_at` / `rust_error_at` overloads for `location_t`, `rich_location`, and `ErrorCode`
  - `rust_be_warning_at`, `rust_warning_at`
  - `rust_be_fatal_error`, `rust_fatal_error`
  - `rust_be_inform`, `rust_inform`
  - `rust_be_get_quotechars`, `rust_open_quote`, `rust_close_quote`
  - `rust_be_debug_p`, `rust_debug_loc`
- `rust_error_code_rule`: `diagnostics::metadata::rule` subclass that formats `E####` descriptions and Rust error-index URLs.
- `Rust::Error` varargs constructors and helper factories implemented through local `va_constructor(...)` overloads.

## Control flow
The file's core pipeline is:
1. `rust_*` frontend functions receive a GCC-diagnostic-style format string and varargs.
2. `expand_message` first rewrites Rust/GCC extensions such as `%m`, `%q`, `%<`, and `%>` via `expand_format`, then delegates ordinary interpolation to `vasprintf`.
3. The resulting `std::string` is passed to the matching `rust_be_*` function.
4. `rust_be_*` calls GCC reporting APIs such as `error_at`, `warning_at`, `inform`, `fatal_error`, or `internal_error`.

When an `ErrorCode` overload is used, the call path wraps the message in a temporary `diagnostics::metadata` object populated by `rust_error_code_rule`, causing GCC diagnostics to carry Rust-style `E####` metadata and an error-index URL.

`Rust::Error` construction is value-oriented rather than immediate-emission oriented. The local `va_constructor` overloads build stored message strings and return `Error` objects, which can later emit via `Error::emit()` from the header.

## Dependencies
- Includes `rust-system.h` and `rust-diagnostics.h`.
- Uses GCC diagnostics APIs, `diagnostics/metadata.h`, `line_table`, and quote globals `open_quote`/`close_quote`.
- Uses `Linemap::location_to_string` for internal error text.

## Integration points
- Called throughout the frontend for all user-facing diagnostics.
- Supplies error-code metadata used by resolver and other passes that report `ErrorCode` enums.
- `rust_debug_loc` is the low-level implementation behind the `rust_debug` macro defined in the header.
- `Rust::Error` objects enable delayed or buffered emission in parser, macro, and analysis code.

## Risks
- `expand_message` allocates with `vasprintf`; allocation failure reports an error and then asserts, so low-memory behavior is not graceful.
- Rich-location overloads sometimes `const_cast` because GCC APIs want mutable `rich_location*`.
- Format-string handling is custom and must remain aligned with the header contract; a mismatch could corrupt messages or quoting.
- Cached quote characters assume GCC quote style is effectively stable after first fetch.

## Test/build signals
- No direct selftests are in this file.
- Compiler-visible behavior includes formatted Rust error codes and URLs, which are easy integration-test targets.
- `static_assert` in `rust_error_code_rule::format_error_code` guards the enum underlying type at build time.
