# Research: sources/gcc/gcc/go/gofrontend/go-diagnostics.cc

## Purpose
- `go-diagnostics.cc` implements the frontend-side formatting layer for errors, warnings, fatal errors, info messages, and debug output. Its job is to accept GCC-style diagnostic format strings, expand the Go frontend's custom extensions, and forward the finished string to backend-provided reporting hooks.

## Important APIs/Data Structures
- `expand_format(const char* fmt)` rewrites format strings before `vasprintf` sees them. It handles `%m`, `%<`, `%>`, and `%qX` quoting extensions that are documented in the matching header.
- `expand_message(const char* fmt, va_list ap)` combines `expand_format` with `vasprintf`, producing a final `std::string`.
- `go_error_at`, `go_warning_at`, `go_fatal_error`, and `go_inform` are the public variadic entry points. `go_debug` is separate and intentionally uses plain `printf` formatting rather than GCC diagnostic formatting.
- `cached_open_quote` and `cached_close_quote` memoize backend quote characters retrieved through `go_be_get_quotechars`.

## Control Flow
- Public reporting entry points start a `va_list`, call `expand_message`, then pass the final string to the corresponding backend hook such as `go_be_error_at`.
- `expand_message` first rewrites the format string, then delegates normal substitution to `vasprintf`. If allocation fails, it reports a backend error at `Linemap::unknown_location()` and asserts.
- Quote character lookup is lazy. `go_open_quote` and `go_close_quote` populate both cached pointers on first use, then reuse them for all later diagnostics.
- `go_debug` bypasses the diagnostic extension system, formats directly with `vasprintf`, and forwards the message via `go_be_inform`.

## Dependencies
- The file includes only `go-diagnostics.h`, but it relies transitively on backend utilities such as `xstrerror`, `go_assert`, `go_unreachable`, and the `Linemap` static helpers made available through included headers.
- It depends on backend implementations of `go_be_error_at`, `go_be_warning_at`, `go_be_fatal_error`, `go_be_inform`, and `go_be_get_quotechars`.

## Integration Points
- All frontend passes that need user-visible diagnostics route through this file, including parser, type checker, lowering logic, and backend-adapter code.
- `go.cc` depends on this behavior indirectly when it reports file-open failures with `%m`, which specifically relies on this formatter's errno expansion.
- `go-linemap.h` integration matters for fallback error locations when formatting itself fails.

## Risks
- The formatting extensions are preprocessed manually. Any mismatch between the rewritten format string and the actual variadic arguments will surface only at runtime.
- Quote character caching is process-global and unsynchronized. That is acceptable in a single-threaded frontend flow, but it would be unsafe if diagnostics were emitted concurrently with backend quote-style mutation.
- Allocation failure handling reports through the same backend channel it is trying to prepare for, so severe allocator issues can collapse into assertion failures rather than graceful degradation.

## Test/Build Signals
- The file uses GCC format attributes declared in the header, which gives compile-time checking for most public diagnostic entry points.
- The explicit pragma around `expand_message` indicates a known warning-suppression point, which is a maintenance signal for compiler-version-sensitive builds.
- There are no direct tests in the file; practical validation comes from any frontend path that emits `%m`, `%q`, `%<`, or `%>` diagnostics and from successful compilation of call sites against the declared attributes.
