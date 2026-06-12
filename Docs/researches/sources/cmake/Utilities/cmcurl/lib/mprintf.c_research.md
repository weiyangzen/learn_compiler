# Research: sources/cmake/Utilities/cmcurl/lib/mprintf.c

## Purpose
`mprintf.c` is curl's custom printf implementation. It parses format strings into an internal representation, reads arguments in a controlled way, and emits formatted output through callback-based sinks for strings, dynamic buffers, allocated strings, and `FILE *` streams.

## Important APIs and Data Structures
- `FormatType` classifies supported argument kinds, including width/precision parameters.
- `struct va_input` stores parsed input arguments in normalized form.
- `struct outsegment` stores output fragments plus the formatting metadata needed to render each argument.
- `parse_flags()`, `parse_conversion()`, and `parsefmt()` form the parser.
- `formatf()` is the central executor; it iterates segments and dispatches to formatting helpers.
- `out_number()`, `out_string()`, `out_pointer()`, and `out_double()` render the major supported specifier categories.
- Public entry points include `curl_mvsnprintf()`, `curl_msnprintf()`, `curl_msprintf()`, `curl_mprintf()`, `curl_mfprintf()`, `curl_mvsprintf()`, `curl_mvprintf()`, `curl_mvfprintf()`, `curlx_dyn_vprintf()`, `curl_mvaprintf()`, and `curl_maprintf()`.
- `Curl_ldigits` and `Curl_udigits` provide shared hex digit tables.

## Control Flow
- `parsefmt()` scans the format string, splits it into literal and conversion segments, resolves positional-parameter usage, and eagerly reads the required `va_list` arguments into the `input` array.
- Width and precision can come from literals or arguments, with explicit checks for illegal positional mixes, gaps, overflow, or duplicate argument reuse.
- `formatf()` walks the parsed output segments, emits literal substrings directly, resolves effective width/precision, and calls the appropriate renderer based on the stored input type.
- Sink-specific wrappers (`addbyter`, `alloc_addbyter`, `storebuffer`, `fputc_wrapper`) adapt `formatf()` to fixed buffers, `dynbuf`, heap-allocated strings, or `FILE *`.
- Dynamic-string helpers free or return buffers based on parser/allocator success.

## Dependencies
- The file depends on `curlx/dynbuf.h`, `curl_printf.h`, `curlx/strparse.h`, and `curlx/snprintf.h`.
- It also relies on many portability macros from `curl_setup.h`, including integer-size macros and Windows formatting helpers.

## Integration Points
- `memdebug.c` uses `curl_mfprintf()` and `curl_mvsnprintf()` for its logging path, so this file underpins debug diagnostics as well as general formatting.
- `mime.c` uses `curl_mvaprintf()` when generating MIME headers.
- The callback-based core makes the formatter reusable anywhere curl needs custom output sinks without depending on libc `printf` behavior.

## Risks
- The supported format set is intentionally selective; unsupported or malformed conversions are largely ignored rather than diagnosed like a full libc implementation.
- Argument parsing is capped at `MAX_PARAMETERS` and `MAX_SEGMENTS`, so unusually complex format strings can fail silently by returning zero-length results from `formatf()`.
- Float formatting still delegates to platform `snprintf()` after constructing a normalized format string, so behavior is only partially under curl's control.
- Because `formatf()` reads and stores arguments after parsing, parser correctness is critical for varargs safety.

## Test/Build Signals
- The file exports a full family of curl-specific printf variants, which is a strong link-time signal that curl is not using libc formatting directly for these paths.
- It includes multiple parser error codes and portability branches (`_WIN32`, size-based macros), indicating this file is meant to be built across many targets.
- No explicit unit-test annotation appears in the file, but the parser structure is clearly designed for deterministic validation.
