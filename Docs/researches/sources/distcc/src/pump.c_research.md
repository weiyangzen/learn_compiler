# Research: sources/distcc/src/pump.c

## Purpose
- Handles bulk data transfer from one file descriptor to another, with optional decompression support for distcc’s pump-style data path.

## Important APIs/Data Structures
- Exports `dcc_r_bulk` and `dcc_pump_readwrite`.
- Works with raw fds, byte counts, and compression mode enums.
- `dcc_r_bulk` dispatches based on compression choice; `dcc_pump_readwrite` is the plain-copy implementation.

## Control Flow
- `dcc_r_bulk` returns immediately on zero-size input, chooses direct copy for `DCC_COMPRESS_NONE`, or delegates to an unlisted LZO receive path for compressed input.
- `dcc_pump_readwrite` loops while bytes remain, reading bounded chunks with read-timeout handling and writing them out fully before continuing.

## Dependencies
- Depends on `io.c` timeout helpers and `exitcode.h`.
- Compression-specific behavior relies on unlisted `dcc_r_bulk_lzo1x`.

## Integration Points
- Sits under remote compile result transfer or include/pump transport paths where large byte streams move between sockets and files.

## Risks
- Static internal buffer size and loop structure are simple but need careful handling of short reads/writes.
- Compression-mode mismatches would surface as corrupted or stalled transfers.

## Test/Build Signals
- Good target for pipe/socket-based transfer tests with both exact-size and partial-transfer scenarios.
- Small file, but on a critical transport path.
