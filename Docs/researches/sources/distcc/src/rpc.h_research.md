# Research: sources/distcc/src/rpc.h

## Purpose
Declares the shared token-RPC interface used by distcc clients and servers to frame requests, responses, arguments, and strings.

## Important APIs/data structures
- Header/result helpers: `dcc_x_result_header()`, `dcc_r_result_header()`, `dcc_x_cc_status()`, `dcc_r_cc_status()`.
- Core token helpers: `dcc_x_token_int()`, `dcc_r_token_int()`, `dcc_r_sometoken_int()`.
- Counted string helpers: `dcc_x_token_string()` and `dcc_r_token_string()`.
- Diagnostics: `dcc_explain_mismatch()`.
- Request parsing exports: `dcc_r_request_header()` and `dcc_r_argv()`.

## Control flow
The header itself has no logic, but it defines the narrow sequencing contract that implementation files follow: request header first, then argument/file tokens, then result header and status on the response path.

## Dependencies
Requires the protocol/version enums from broader distcc headers and standard `size_t` visibility for mismatch diagnostics.

## Integration points
Included anywhere protocol frames are produced or consumed, especially server request parsing, remote client submission, and result handling.

## Risks
The header exposes a mixed set of declarations implemented across `rpc.c` and `srvrpc.c`; consumers need the correct link set. It also declares result-reader functions that are not implemented in this file subset, so understanding the complete protocol still depends on neighboring modules.

## Test/build signals
Successful linking of protocol code and stable client/server frame compatibility are the main signals. There are no local tests in the header.
