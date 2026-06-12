# Research: sources/cmake/Utilities/cmcurl/lib/curl_get_line.c
## Purpose
Reads complete logical lines from text files used by curl state loaders. It normalizes EOF behavior so callers always receive newline-terminated lines, even when the last physical line lacks a trailing newline.

## Important APIs/Data Structures
The only exported function is `Curl_get_line(struct dynbuf *buf, FILE *input, bool *eof)`. It uses a small stack buffer plus the caller-owned `dynbuf` accumulator to assemble arbitrarily longer lines up to the dynbuf's configured limit.

## Control Flow
The function resets the destination dynbuf, repeatedly calls `fgets()`, appends chunks, and stops when a newline appears in the accumulated buffer. If EOF arrives before a newline, it appends one artificially; if `ferror()` is set, it returns `CURLE_READ_ERROR`.

## Dependencies
It depends on `curl_get_line.h` and therefore on `curlx/dynbuf.h`. File I/O uses standard `FILE *` routines only.

## Integration Points
Cookie-file loading and similar text-state readers can call this helper to avoid bespoke partial-line logic. The newline-normalization behavior is especially useful for parsers that assume line-oriented input.

## Risks
The helper intentionally changes EOF semantics by synthesizing a newline, which simplifies callers but can hide the distinction between terminated and unterminated final lines. It also inherits whatever maximum-size policy the caller configured in the dynbuf.

## Test/Build Signals
The function is compiled only when at least one of cookies, alt-svc, HSTS, or netrc support is enabled. Good tests include long lines split across multiple `fgets()` calls, newline-less EOF, and read-error propagation.
