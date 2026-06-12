# Research: sources/distcc/include_server/test_data/distcc/src/bulk.h

## Purpose
Declares file-transfer helpers used by distcc’s bulk I/O and RPC layers.

## Important APIs/Data Structures
- Receive/send APIs: `dcc_r_file`, `dcc_r_fifo`, `dcc_x_file`, `dcc_r_file_timed`, `dcc_r_token_file`.
- File helpers: `dcc_open_read`, `dcc_copy_file_to_fd`.
- Multi-file RPC helpers: `dcc_x_many_files`, `dcc_r_many_files`.
- Uses `enum dcc_compress` for compression mode selection.

## Control Flow
This header is declaration-only. Callers open or identify files, choose a compression mode, and then ship or receive file payloads through distcc protocol helpers.

## Dependencies
Depends on types like `off_t`, `size_t`, and `enum dcc_compress`, so it integrates with the wider `distcc.h` contract.

## Integration Points
Included by client and server RPC code to move source, object, and dependency files between processes or machines.

## Risks
The APIs mix filenames, file descriptors, sizes, and compression flags, so misuse can easily create truncation, timeout, or protocol errors.

## Test/Build Signals
The fixture is a realistic parser target because it exposes many prototypes and cross-header type references without needing implementation files.
