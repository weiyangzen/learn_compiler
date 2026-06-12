# Research: sources/cmake/Utilities/cmliblzma/liblzma/api/lzma/index.h

## Purpose
This header defines the `.xz` Index abstraction for recording per-Block and per-Stream metadata, computing sizes, iterating for random access, and encoding/decoding Index fields and whole-file structural information.

## Important APIs/data structures
The primary opaque type is `lzma_index`. The rich iterator type `lzma_index_iter` exposes nested `stream` and `block` views, and `lzma_index_iter_mode` controls traversal. Main APIs include allocation/free, append, stream-flags and padding setters, size/query helpers, iterator init/next/locate, concatenation/duplication, Index encoder/decoder, buffer helpers, and `lzma_file_info_decoder`.

## Control flow
A common flow is: build an index by appending Block sizes, optionally attach stream flags/padding, query sizes or iterate, then encode it. The reverse path decodes Index structures from stream or buffer APIs. `lzma_file_info_decoder` is more complex: `lzma_code` may return `LZMA_SEEK_NEEDED`, requiring the caller to reposition input before continuing.

## Dependencies
This file depends on `lzma_vli`, `lzma_stream`, `lzma_allocator`, `lzma_stream_flags`, and Block size semantics documented in `block.h`.

## Integration points
It bridges stream/block processing with random-access use cases. `stream_flags.h` contributes integrity-check metadata, while `container.h` decoders ultimately produce the file structures that this API models.

## Risks
Iterator validity and ownership rules are the main hazards. Concatenation invalidates iterators pointing to `src`, and some operations can make file/index sizes exceed format limits. Random-access consumers must also distinguish stream-relative and file-relative offsets correctly.

## Test/build signals
Important signals are append/query consistency, iterator traversal modes, locate semantics, concatenated-stream handling, memlimit behavior in decode paths, and seek-driven file-info decoding. Thread-safety expectations around const versus mutable access are another design contract worth exercising.
