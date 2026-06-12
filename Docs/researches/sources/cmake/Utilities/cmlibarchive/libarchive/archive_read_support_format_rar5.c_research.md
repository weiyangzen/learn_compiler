# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_format_rar5.c

## Purpose
This file implements libarchive's RAR5 reader. It handles detection, header parsing, entry metadata extraction, compressed-block decoding, post-decompression filter application, multivolume continuation, checksum verification, and cleanup for the RAR v5 format. Compared with the legacy RAR reader, this implementation explicitly targets the newer block-oriented RAR5 container and its Huffman/LZ-style decompression model.

## Important APIs/Data Structures
`archive_read_support_format_rar5` is the exported registration function. It allocates `struct rar5`, initializes its filter deque and encryption-detection state, and registers the format with bid, options, header, data, skip, seek, cleanup, capability, and encryption-query callbacks.

`struct rar5` is the top-level context. Key substructures are:
- `generic_header`, storing per-base-header flags such as `split_before` and `split_after`.
- `main_header`, storing archive-level flags like `volume`, `solid`, and current volume number.
- `file_header`, storing per-entry unpacked size, timestamps, CRC/BLAKE2sp state, redirection metadata, solid state, and EOF bookkeeping.
- `comp_state`, storing decompression state: window buffers, Huffman decode tables, filter deque, block parser state, last write pointers, solid offsets, and flags for initialization, multivolume switching, and encrypted-buffer invalidation.
- `bit_reader` and `compressed_block_header`, which drive compressed-block parsing.
- `multivolume`, which stores expected next volume number and temporary merged block data.

Major APIs/callbacks are `rar5_bid`, `rar5_read_header`, `rar5_read_data`, `rar5_read_data_skip`, `rar5_seek_data`, `rar5_cleanup`, `rar5_capabilities`, and `rar5_has_encrypted_entries`.

Major internal building blocks are:
- container/header parsing: `process_base_block`, `process_head_main`, `process_head_file`, `process_head_service`, and the `parse_file_extra_*` family;
- decompression support: `parse_tables`, `parse_block_header`, `decode_number`, `do_uncompress_block`, `process_block`, `do_uncompress_file`, and `uncompress_file`;
- filter/postprocessing support: `parse_filter`, `apply_filters`, `run_delta_filter`, `run_e8e9_filter`, `run_arm_filter`, and the circular deque helpers;
- streaming/output support: `push_data_ready`, `use_data`, `push_window_data`, `do_unstore_file`, and `do_unpack`;
- integrity checks: `update_crc`, `verify_checksums`, and `verify_global_checksums`.

## Control Flow
Registration starts in `archive_read_support_format_rar5`. It allocates the context, calls `rar5_init`, and registers the read-format callbacks. `rar5_bid` recognizes either a direct RAR5 signature or a signature embedded in an MZ/ELF self-extracting wrapper.

Header reading begins in `rar5_read_header`. On the first call it initializes archive-format metadata and optionally skips an SFX prefix. It then consumes the magic bytes once and repeatedly calls `process_base_block` until it reaches a file-bearing header or EOF.

`process_base_block` is the main container dispatcher. It skips leftover file bytes, reads the base-header CRC and variable-length header size, validates header CRC32, then parses a header id and header flags. `HEAD_MAIN` is handled by `process_head_main`, which records archive-wide solid/multivolume state and parses locator extras. `HEAD_FILE` is handled by `process_head_file`, which builds an `archive_entry`, validates file and compression metadata, records dictionary size and method, loads name/OS/mtime/CRC fields, and parses optional extras for hash, timestamps, redirection, owner, version, or encryption. `HEAD_SERVICE` reuses file parsing but immediately skips the service payload and retries to the next block. `HEAD_CRYPT` marks metadata and data as encrypted and fails because decryption is unsupported. `HEAD_ENDARC` either ends extraction or transitions toward the next volume.

Data reading starts in `rar5_read_data`. It first rejects encrypted headers/data and directory entries, then returns any already-queued output via `use_data`. If no output is queued and the file is not finished, it delegates to `do_unpack`.

`do_unpack` branches by entry kind and compression method. Service files and stored files use `do_unstore_file`, which reads raw chunks, advances multivolume streams when needed, and updates checksums. Compressed files use `uncompress_file`, which repeatedly calls `do_uncompress_file` until it gets something other than `ARCHIVE_RETRY`.

`do_uncompress_file` is the main streaming decompression coordinator. It initializes the window for new streams, ensures dictionary size is valid, asks `process_block` to decode more compressed-block data when needed, applies pending filters if enough bytes exist, and emits unfiltered ranges before the first unapplied filter with `push_window_data`. `process_block` reads a compressed-block header, optionally merges split blocks across volumes, optionally parses new Huffman tables, and calls `do_uncompress_block`.

`do_uncompress_block` is the literal interpreter. It walks the compressed stream using the decode tables, writes literals to the circular window, copies repeated strings from previous output, updates repeat-distance caches, and registers postprocessing filters. When enough window data exists, later stages apply filters and queue output blocks through `push_data_ready`.

Finalization happens back in `rar5_read_data`: once the packed stream is exhausted and `last_write_ptr` reaches `file.unpacked_size`, the file is marked EOF and `verify_global_checksums` checks CRC32 and optional BLAKE2sp hashes before reporting success.

Skipping uses `rar5_read_data_skip`. For solid archives it cannot simply consume bytes, because later entries depend on reconstructed dictionary state, so it repeatedly invokes `rar5_read_data` in `skip_mode` to rebuild the window while discarding output. For non-solid archives it consumes remaining packed bytes directly. Seeking is intentionally unsupported and always fails in `rar5_seek_data`.

## Dependencies
This implementation depends on libarchive private reader infrastructure: `__archive_read_register_format`, `archive_check_magic` via helper `get_archive_read`, read/consume helpers, error reporting, and `archive_entry` mutation APIs.

Metadata parsing relies on `archive_entry`, `archive_entry_locale`, `archive_entry_private`, and `archive_time_private`. Endian decoding comes from `archive_endian.h`. CRC32 is taken from zlib when present or `archive_crc32.h` otherwise. Optional strong hashing uses `blake2.h` or libarchive's `archive_blake2.h` fallback.

The file also uses `archive_ppmd7_private.h` headers, though the prominent decompression logic here is the RAR5-specific Huffman/LZ/filter machinery implemented locally. Standard C dependencies cover allocation, limits, time handling, and optional `errno.h`.

## Integration Points
The main integration point is the libarchive format-registration contract. Once enabled, callers interact only through the normal `archive_read` API surface, while this file translates RAR5 headers and streams into `archive_entry` metadata and output byte ranges.

`process_head_file` maps RAR5 metadata into libarchive structures: pathname, mode, size, timestamps, ownership, symlink/hardlink targets, and encryption flags. That makes it the key bridge between RAR5 container semantics and the generic archive API.

The decompressor is tightly integrated with libarchive's streaming semantics. The `data_ready` FIFO stores output slices until `rar5_read_data` can hand them to the caller, and skip mode intentionally suppresses queued output while still maintaining solid-dictionary state.

Multivolume support is another major integration point. `process_base_block`, `advance_multivolume`, `merge_block`, and `do_unstore_file` coordinate continuation across split archives while keeping libarchive's streaming cursor consistent.

## Risks
RAR5 support is feature-rich but highly stateful. Header parsing, block decoding, filter scheduling, solid-stream reuse, and multivolume switching all update shared mutable state. That makes subtle ordering bugs particularly plausible, especially around `switch_multivolume`, `block_parsing_finished`, `all_filters_applied`, and output offsets stored in `data_ready`.

Encrypted data and encrypted headers are explicitly unsupported. The file detects and reports them, but any workflow expecting password-protected RAR5 extraction will fail hard.

Solid-archive skipping is inherently risky because skip mode still performs decompression to preserve future dictionary state. Failures there could surface only on later entries, not necessarily where corruption first appears.

The code contains many sanity checks that guard against malformed dictionaries, invalid host OS values, impossible directory/data combinations, bad filter parameters, and oversized headers. Those checks are useful, but they also mean compatibility is intentionally conservative and some edge-case archives may be rejected.

Memory pressure is a practical risk. Window buffers can grow up to 64 MiB, block headers can be up to 2 MiB, and split-block merge paths allocate temporary buffers. Large or adversarial archives stress both allocation and state management.

## Test/Build Signals
Build-time variability is explicit in the preprocessor: CRC32 can come from zlib or libarchive fallback code, and BLAKE2sp can come from system `blake2.h` or `archive_blake2.h`. The file also contains compile-time debug knobs such as `CHECK_CRC_ON_SOLID_SKIP`, `DONT_FAIL_ON_CRC_ERROR`, and `DEBUG`, which signal important alternate validation modes.

In-file test signals include:
- standard and SFX signature bidding,
- header CRC rejection in `process_base_block`,
- main/file/service/end-of-archive dispatch,
- parsing of extra fields for hash, timestamps, redirection, owner, and version,
- rejection of unsupported encrypted headers/data,
- stored and compressed payload paths,
- filter application for DELTA, E8/E9, and ARM transforms,
- multivolume block merging and continuation,
- solid-archive skip-mode behavior,
- final CRC32 and BLAKE2sp verification.

The large number of explicit programmer/file-format error branches suggests the intended test strategy is behavior-driven: feed malformed headers, invalid dictionary sizes, unsupported host OS values, broken filters, truncated blocks, and checksum mismatches, then assert the corresponding libarchive status and error text.
