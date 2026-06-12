# Research: sources/distcc/src/bulk.h

## Purpose
`bulk.h` declares the bulk file-transfer APIs shared by distcc's client and server RPC implementations.

## Important APIs/Data Structures
- Receive-side declarations: `dcc_r_file`, `dcc_r_fifo`, `dcc_r_file_timed`, `dcc_r_token_file`, `dcc_r_many_files`.
- Send-side declarations: `dcc_x_file`, `dcc_x_many_files`.
- Local-file helpers: `dcc_open_read`, `dcc_copy_file_to_fd`.
- The interface is parameterized by `enum dcc_compress` from `distcc.h`.

## Control Flow
The header itself has no runtime flow; it groups the file-transfer contract used by network protocol code.

## Dependencies
The declarations depend on `enum dcc_compress`, `off_t`, and `size_t` being visible from prior includes. As with several older distcc headers, that dependence is implicit rather than self-contained.

## Integration Points
`clirpc.c` uses the send declarations, `remote` and `srvrpc` code use both send and receive paths, and utility modules such as `emaillog.c` reuse the local-file helpers.

## Risks
Because the header omits some direct system includes, include ordering matters. The transfer interfaces also assume that callers supply the correct compression mode and protocol token sequencing; the header does not enforce those invariants.

## Test/Build Signals
Compilation of every bulk-transfer consumer is the main build signal. Functional tests should exercise matching send/receive pairs for both compressed and uncompressed protocol versions.
