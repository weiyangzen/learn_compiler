# Research: sources/cmake/Utilities/cmlibrhash/librhash/rhash.c

## Purpose
`rhash.c` is the LibRHash implementation hub for CMake's vendored hash library. It owns library initialization, multi-algorithm context allocation, incremental update/finalize flows, file hashing, context import/export, digest formatting, and the message-based control surface exposed through `rhash_transmit()`.

## Important APIs/Data Structures
- Public entry points include `rhash_library_init()`, `rhash_init[_multi]()`, `rhash_update()`, `rhash_final()`, `rhash_reset()`, `rhash_free()`, `rhash_msg()`, `rhash_file_update()`, `rhash_file()`, `rhash_export()`, `rhash_import()`, `rhash_print()`, and `rhash_transmit()`.
- `rhash_context_ext` is the real working object behind the public `struct rhash_context`; it stores state flags, callback hooks, the selected hash vector, and per-algorithm contexts allocated in one aligned block.
- `rhash_vector_item` pairs `hash_info` metadata with a concrete algorithm context pointer.
- `export_header` serializes common context state for import/export.

## Control Flow
- `rhash_library_init()` initializes algorithm metadata and optionally plugs in OpenSSL-backed implementations.
- `rhash_alloc_multi()` validates algorithm IDs, computes aligned storage requirements, allocates one block, wires each vector entry to algorithm metadata, and optionally runs each algorithm's `init`.
- `rhash_update()` rejects canceled contexts, increments `msg_size`, and dispatches the input chunk to every selected algorithm's `update` callback.
- `rhash_final()` skips duplicate work when auto-finalization already happened, then calls each algorithm's `final` callback and marks the context finalized.
- `rhash_file_update()` reads the stream in 8 KiB aligned chunks, feeds `rhash_update()`, and invokes the optional progress callback after each successful read.
- `rhash_export()` and `rhash_import()` serialize or rebuild the aggregate context, using algorithm-specific helpers for contexts flagged as special-export cases.
- `rhash_transmit()` is a message multiplexer for advanced operations such as cancellation, finalization state queries, auto-final toggling, OpenSSL mask management, and raw per-algorithm context lookup.

## Dependencies
- Pulls algorithm registry and metadata from `algorithms.h`.
- Uses byte swapping and encoding helpers from `byte_order.h` and `hex.h`.
- Relies on aligned allocation and atomic compare-and-swap macros from `util.h`.
- Uses `ustd.h` for integer and portability definitions.

## Integration Points
- This file is the bridge between the small algorithm implementations like `sha1.c`, `sha256.c`, `sha3.c`, and `sha512.c` and the public LibRHash API in `rhash.h`.
- File hashing integrates with stdio streams rather than project-specific abstractions, so higher layers only need `FILE*` or filesystem paths.
- Windows builds hook `DllMain` to call `rhash_library_init()` when built as a DLL.

## Risks
- Correctness depends on registry metadata such as `context_size`, `digest_diff`, byte-swap flags, and import/export hooks staying consistent with each algorithm implementation.
- Context cancellation is best-effort and state-based; callers must still coordinate external lifetime and I/O cancellation.
- Import/export is disabled behind `NO_IMPORT_EXPORT`; callers relying on persistence need build-time support.
- Formatting and reversed-digest behavior are flag-sensitive and could silently produce unexpected output if the caller mixes flags incorrectly.

## Test/Build Signals
- The file explicitly supports large-file builds through `_FILE_OFFSET_BITS 64` and related macros.
- Optional OpenSSL integration is compile-time gated with `USE_OPENSSL`.
- Import/export behavior is compile-time gated with `NO_IMPORT_EXPORT`.
- Aligned I/O buffers and state assertions indicate this file benefits from runtime tests that cover multi-hash contexts, cancellation, import/export round-trips, and file hashing on large inputs.
