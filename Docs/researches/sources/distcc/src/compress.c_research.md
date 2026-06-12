# Research: sources/distcc/src/compress.c

## Purpose
`compress.c` implements distcc's LZO-based compression and decompression for bulk protocol payloads.

## Important APIs/Data Structures
- Global `work_mem[LZO1X_1_MEM_COMPRESS]`: scratch space for miniLZO operations.
- `dcc_compress_file_lzo1x(...)`: reads an input file descriptor into memory and compresses it.
- `dcc_compress_lzo1x_alloc(...)`: compresses an in-memory buffer into a newly allocated output buffer.
- `dcc_r_bulk_lzo1x(...)`: reads compressed bytes from the network, repeatedly attempts decompression into an output buffer, and writes the plaintext to an output descriptor.

## Control Flow
Compression is one-shot: the whole input is read into memory, compressed into a single destination buffer, and returned to the caller. Decompression reads the full compressed payload, guesses an output buffer size, and retries with doubled capacity whenever miniLZO reports `LZO_E_OUTPUT_OVERRUN`, finally writing the successful plaintext to the caller's descriptor.

## Dependencies
This file depends on miniLZO, low-level read/write helpers from distcc, tracing, exit codes, and standard allocation APIs.

## Integration Points
`bulk.c` calls the compression functions when sending or receiving compressed bulk files. Protocol version handling in higher layers decides when this module is used.

## Risks
The implementation favors simplicity over streaming, so both compression and decompression buffer whole payloads in memory. Very large files can therefore cause high memory pressure. Decompression buffer growth has a `FIXME` around overflow checks, so adversarial or corrupted payload lengths deserve caution.

## Test/Build Signals
Signals include successful round-trip compression/decompression, expected size/rate trace messages, and robust handling of output-buffer overruns during decompression retries.
