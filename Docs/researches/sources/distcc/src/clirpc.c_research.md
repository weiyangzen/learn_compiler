# Research: sources/distcc/src/clirpc.c

## Purpose
`clirpc.c` implements the client half of distcc's RPC framing: request header emission, argv and working-directory transfer, retrieval of remote compilation results, and pump-mode multi-file upload helpers.

## Important APIs/Data Structures
- `dcc_x_req_header(...)`: writes the `"DIST"` protocol header with a protocol version.
- `dcc_x_argv(...)`: sends an argument count token and each argument string token.
- `dcc_x_cwd(...)`: optionally sends the client's current working directory under `"CDIR"`.
- `dcc_retrieve_results(...)`: reads the `"DONE"` response header, compiler status, stderr/stdout payloads, object file, and optional `.d` file.
- Pump helpers: `dcc_read_link`, `dcc_is_link`, and `dcc_x_many_files(...)`.

## Control Flow
The request side serializes header, argv, and cwd using token-oriented helpers. The response side verifies protocol version, records phase transitions, saves remote stderr into a temp file for deferred display/email, streams remote stdout directly to local stdout, then conditionally receives object and dependency files if the remote compiler succeeded. Pump multi-file upload walks the include-server file list, resolves original names, distinguishes placeholder directories, symlinks, and regular files, and sends appropriate `"NAME"`, `"LINK"`, or `"FILE"` records.

## Dependencies
This file depends on the bulk-transfer layer, RPC token helpers, host-definition/protocol metadata, state tracking, include-server filename mapping, and email-log support.

## Integration Points
`remote` and `compile.c` call these routines around the remote compile transaction. Pump mode specifically depends on the include server interface and the server-side counterpart that receives many files.

## Risks
Protocol sequencing is strict; mismatched tokens or protocol versions fail the whole job. `dcc_retrieve_results()` deliberately defers stderr presentation until after it knows whether local retry is needed, so callers must preserve the temp-file lifecycle. The pump multi-file path assumes LZO-compressed file contents for protocol version 3 and will not transparently adapt if that assumption changes.

## Test/Build Signals
Strong signals are successful request/response exchanges across protocol versions, correct remote stderr capture, proper object/dependency retrieval, and correct handling of symlinks and directory placeholders in pump mode.
