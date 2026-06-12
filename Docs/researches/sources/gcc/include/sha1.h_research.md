# Research: sources/gcc/include/sha1.h

## Purpose
This header declares a streaming SHA-1 digest interface used for hashing memory buffers and file streams. It supports incremental updates, finalization, and CPU-specific selection of the block-processing routine.

## Important APIs/Data Structures
`sha1_uint32` and `sha1_uintptr` are portability typedefs chosen through compile-time width detection. `struct sha1_ctx` holds the five SHA-1 state words (`A` through `E`), running byte count in `total[2]`, buffered byte count `buflen`, and a 32-word staging buffer.

Primary APIs are `sha1_init_ctx`, `sha1_process_block`, `sha1_process_bytes`, `sha1_choose_process_bytes`, `sha1_finish_ctx`, `sha1_read_ctx`, `sha1_stream`, and `sha1_buffer`. `sha1_process_bytes_fn` abstracts the chosen byte-processing implementation.

## Control Flow
The normal sequence is initialize context, feed data through `sha1_process_block` or `sha1_process_bytes`, then finalize with `sha1_finish_ctx`. `sha1_read_ctx` exposes the current digest state without consuming pending buffered data. Convenience helpers bypass manual context management for full streams and contiguous buffers. `sha1_choose_process_bytes` selects between the generic processor and any hardware-optimized variant for the current CPU.

## Dependencies
The file uses `<stdio.h>` for stream hashing, optional `<limits.h>` and `<sys/types.h>/<stdint.h>` for type selection, and `ansidecl.h` for portability declarations.

## Integration Points
This interface integrates into build and compiler infrastructure wherever content fingerprints, cache keys, or reproducible identifiers are needed. The stream-based API makes it usable with open `FILE*` objects, while the buffer API fits in-memory data pipelines.

## Risks
The header documents strict block-size requirements for `sha1_process_block`: `len` must be a multiple of 64. It also notes alignment requirements for the output buffer in `sha1_finish_ctx` and `sha1_read_ctx`, which can matter on stricter architectures. More broadly, SHA-1 is cryptographically obsolete for collision resistance, so callers should treat it as a legacy fingerprinting primitive rather than a modern security boundary.

## Test/Build Signals
The preprocessor-based 32-bit type selection is a strong portability signal and should be exercised on varied host configurations. Tests should cover incremental vs. one-shot hashing equivalence, stream and buffer parity, and any CPU-specific `sha1_choose_process_bytes` path producing identical digests.
