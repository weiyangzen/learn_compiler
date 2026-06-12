# Research: sources/distcc/src/auth_common.c

## Purpose
`auth_common.c` contains the GSS-API utility code shared by client and server authentication paths: status logging, buffer/name cleanup, requested-service validation, secure-context deletion, and token framing over distcc sockets.

## Important APIs/Data Structures
- `dcc_gssapi_status_to_log(...)`: expands GSS or mechanism status codes into readable log messages.
- `dcc_gssapi_cleanup(...)`: releases optional input/output buffers and imported names.
- `dcc_gssapi_compare_flags(...)`: validates that returned GSS service flags satisfy requested mutual-authentication, replay, and sequencing requirements.
- `dcc_gssapi_delete_ctx(...)`: tears down a secure context without peer notification.
- `send_token(...)` and `recv_token(...)`: encode tokens as a `"TLEN"` integer followed by raw bytes.

## Control Flow
Most functions are straightforward wrappers. The status logger loops until `gss_display_status()` finishes all message fragments. The flag checker performs independent bit tests and fails on the first missing requested service. Token send/receive routines bridge raw GSS buffers to distcc's token-based RPC helpers.

## Dependencies
The file depends on GSS-API, distcc RPC helpers for token framing, tracing, exit codes, and low-level read/write helpers from the networking layer.

## Integration Points
`auth_distcc.c` and `auth_distccd.c` both rely on this file for common cleanup, logging, flag validation, context deletion, and token transport. That keeps the client and server protocol framing aligned.

## Risks
Authentication correctness depends on these helpers remaining symmetric between both sides. `recv_token()` rejects zero-length tokens and extremely large lengths, which is good for sanity but means protocol peers must never rely on empty-token framing. Cleanup helpers suppress some status values after logging, so callers must not expect detailed error propagation from them.

## Test/Build Signals
Build signals are successful linkage against GSS and distcc RPC utilities. Runtime signals include readable GSS error chains in logs, successful `"TLEN"` framed token exchange, and explicit failures when returned security flags do not match policy.
