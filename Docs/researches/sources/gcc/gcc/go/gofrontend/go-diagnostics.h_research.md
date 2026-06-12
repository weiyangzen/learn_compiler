# Research: sources/gcc/gcc/go/gofrontend/go-diagnostics.h

## Purpose
- `go-diagnostics.h` declares the Go frontend diagnostic interface. It standardizes how frontend code reports warnings, errors, fatal errors, informational notes, and debug output while isolating backend-specific rendering and quote-style choices behind a narrow set of hooks.

## Important APIs/Data Structures
- `GO_ATTRIBUTE_GCC_DIAG` and `GO_ATTRIBUTE_PRINTF` attach compiler format checking to public APIs when supported by GCC.
- Public frontend APIs are `go_error_at`, `go_warning_at`, `go_fatal_error`, `go_inform`, and `go_debug`.
- Quote helper APIs `go_open_quote()` and `go_close_quote()` let callers or formatting logic retrieve backend-preferred quoting delimiters.
- Backend bridge declarations are `go_be_error_at`, `go_be_warning_at`, `go_be_fatal_error`, `go_be_inform`, and `go_be_get_quotechars`.

## Control Flow
- Frontend code calls one of the variadic `go_*` helpers with a `Location` and format string.
- Those helpers are expected to expand custom diagnostic specifiers and forward the fully materialized message to the `go_be_*` backend functions.
- Quote-style resolution is explicitly delegated to the backend through `go_be_get_quotechars`, keeping the frontend formatter independent of target or UI policy.

## Dependencies
- The header includes `go-linemap.h`, so every diagnostic call is anchored on the backend-defined `Location` abstraction and `Linemap` utilities.
- It depends on `<string>` transitively through the backend-facing `std::string` parameters and on GCC attribute support for stronger compile-time checks.

## Integration Points
- This header is the common interface used across parser, semantic analysis, lowering, and driver code such as `go.cc`.
- Backend implementations must provide the `go_be_*` routines declared here, so this header is part of the ABI boundary between frontend and GCC backend glue.
- `go-diagnostics.cc` is the direct implementation counterpart for the frontend-side portion of this interface.

## Risks
- The contract extends standard `printf` formatting with `%q`, `%m`, `%<`, and `%>`. If callers assume plain `printf` semantics everywhere, they may produce confusing messages or invalid expectations about quoting behavior.
- The header cannot enforce that backend implementations treat `Location` consistently or render quote characters coherently, so mismatches show up only during integrated execution.
- `go_debug` intentionally uses a different attribute family from the other reporting functions. Mixing diagnostic formats into `go_debug` would not be handled by the implementation.

## Test/Build Signals
- Format attributes are the main build-time signal: incorrect call-site argument types or counts should be caught by the compiler where the attributes are supported.
- The backend hook declarations provide link-time validation that the surrounding driver/backend layer supplies the required reporting primitives.
- The file contains no direct runtime tests, so coverage comes from integrated compilation paths that trigger warnings, errors, fatal errors, and notes.
