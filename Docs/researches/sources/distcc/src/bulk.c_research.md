# Research: sources/distcc/src/bulk.c

## Purpose
`bulk.c` handles distcc's file-oriented bulk transfers: opening local files safely, sending them with or without compression, receiving them into local paths, and copying file contents between descriptors.

## Important APIs/Data Structures
- `dcc_open_read(...)`: opens a file and reports size, with special handling for `ENOENT`.
- `dcc_x_file(...)`: sends a file under a token with optional compression.
- `dcc_r_file(...)` and `dcc_r_file_timed(...)`: receive a file stream into a local file path and optionally log throughput.
- `dcc_r_token_file(...)`: reads a size token and then receives the file payload.
- `dcc_copy_file_to_fd(...)`: replays a local file to another descriptor.
- `dcc_calc_rate(...)`: computes elapsed seconds and KB/s from two `timeval`s.

## Control Flow
Sending starts with `dcc_open_read()`, then either writes a raw token+payload pair or compresses via `dcc_x_file_lzo1x()`. Receiving ensures parent directories exist, removes pre-existing nonempty files when possible, creates the destination, streams or decompresses the payload, and deletes the output again on failure. Timed wrappers only add `gettimeofday()` measurements and logging.

## Dependencies
The file depends on distcc RPC token helpers, the compression layer in `compress.c`, file-copy helpers such as `dcc_pump_sendfile` or `dcc_pump_readwrite`, directory-creation helpers, and trace/exitcode infrastructure.

## Integration Points
Client and server RPC layers use these routines for `.i`, `.o`, `.d`, stdout/stderr captures, and include-server file bundles. `emaillog.c` also reuses `dcc_open_read()` and `dcc_pump_readwrite()` behavior indirectly through this layer.

## Risks
The file mixes filesystem semantics with protocol semantics, so partial failures can leave users without outputs or with deleted pre-existing outputs. Missing files are treated specially by `dcc_open_read()`, which is useful for absent compiler outputs but can hide upstream assumptions if misused. Very large files rely on `off_t` to `size_t` conversions in downstream helpers.

## Test/Build Signals
Strong signals include successful raw and compressed transfers, cleanup of partially received outputs on failure, correct handling of nonexistent output files, and reasonable throughput logs from `dcc_r_file_timed()`.
