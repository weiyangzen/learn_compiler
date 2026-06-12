# Research: sources/distcc/src/rpc.c

## Purpose
Implements distcc’s lightweight token-based RPC framing for network requests and responses. The protocol uses 4-byte ASCII tokens followed by 8 hex digits and optional payload bytes.

## Important APIs/data structures
- `dcc_x_token_int()` and `dcc_r_token_int()` write/read token-plus-hex-value frames.
- `dcc_x_result_header()` and `dcc_x_cc_status()` emit standard response headers.
- `dcc_r_sometoken_int()` reads an unknown token when the next frame type is branch-dependent.
- `dcc_x_token_string()`, `dcc_r_token_string()`, and `dcc_r_str_alloc()` handle counted strings.
- `dcc_r_argv()` reconstructs an argv vector from repeated `ARGV` records.

## Control flow
Writers serialize values manually into hex to avoid `snprintf()` overhead on hot paths. Readers validate token length, pull exactly 12 bytes, verify the expected token, parse the hex field with `strtoul()`, and optionally allocate/read payload buffers. `dcc_explain_mismatch()` captures extra bytes from the fd and logs a printable prefix to help diagnose protocol derailments.

## Dependencies
Built on lower-level I/O helpers such as `dcc_readx()` and `dcc_writex()` from elsewhere in distcc, plus logging from `trace.h` and fallback formatting declarations from `snprintf.h`.

## Integration points
This file is shared by both client and server protocol handling. `serve.c`, `srvrpc.c`, and remote execution paths rely on these helpers to exchange headers, argv lists, file metadata, and status codes.

## Risks
`dcc_r_str_alloc()` returns `EXIT_OUT_OF_MEMORY` on a failed read as well as actual allocation problems, which blurs failure causes. The code trusts peer-supplied lengths and can allocate large buffers if upstream validation is absent. Any token mismatch is treated as a hard protocol failure.

## Test/build signals
The primary signal is cross-version client/server interoperability, especially correct handling of `DIST`, `DONE`, `STAT`, string tokens, and argv reconstruction. Logging around mismatch context is the main debugging aid when builds or remote jobs fail mid-stream.
