# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_format_xar.c

## Purpose
This file implements libarchive's xar reader, including platform capability checks, xar header bidding, decompression and checksum handling, XML TOC parsing, heap-ordered file scheduling, hardlink reconstruction, xattr loading, and data streaming for archived file contents. It is the complete format adapter for turning a xar archive into `archive_entry` objects and payload streams.

## Important APIs/data structures
- `archive_read_support_format_xar()` either registers the format or returns `ARCHIVE_WARN` with "Xar not supported on this platform" when XML, zlib, or digest prerequisites are missing.
- `struct xar` is the central reader state. From the visible usage, it tracks TOC parsing progress, current stream offset, heap base, per-entry decode/checksum state, decompressor objects, XML parser state, output buffers, pending files, hardlink bookkeeping, unknown tags, and charset conversion.
- `struct xar_file` models each TOC file node. It stores parent/child relationships, `has` bitflags, offsets, compressed and uncompressed sizes, encoding, checksum expectations, pathname/symlink/user/group strings, uid/gid/mode/device metadata, inode and link data, file flags, and a linked list of xattrs.
- `struct xattr` represents one extended attribute payload with its own offset/length/size/encoding/checksum metadata.
- `struct hdlink` collects deferred hardlink relationships until the original file entry is known.
- `struct heap_queue` is a min-heap ordered by file id; `heap_add_entry()` and `heap_get_entry()` ensure entries are emitted in TOC id order rather than raw parse order.
- `enum xmlstatus` encodes the XML state machine used by `xml_start()`, `xml_end()`, and `xml_data()`.
- Main read callbacks are `xar_bid()`, `xar_read_header()`, `xar_read_data()`, `xar_read_data_skip()`, and `xar_cleanup()`.
- Content helpers include `move_reading_point()`, `rd_contents_init()`, `rd_contents()`, `decompression_init()`, `decompress()`, `decompression_cleanup()`, `checksum_init()`, `checksum_update()`, and `checksum_final()`.

## Control flow
- Registration first checks compile-time prerequisites. Without XML parsing support, zlib, and MD5/SHA1 digest support, the file provides a stub that rejects xar at runtime.
- `xar_bid()` reads the fixed-size xar header and verifies magic, header size, header version, and supported TOC checksum algorithms.
- `xar_read_header()` lazily initializes UTF-8 conversion and calls `read_toc()` on the first header request.
- `read_toc()` reads the fixed xar header, records compressed and uncompressed TOC sizes, initializes gzip decompression plus TOC checksum handling, and dispatches TOC parsing to one of three XML back ends: libxml2 xmlReader, Expat/BSDXML, or XmlLite.
- The XML back ends all feed the same internal state machine. `xml_start()` creates `xar_file` and `xattr` objects, records structural context, decodes file type and link attributes, captures compression/checksum algorithms, and routes unknown tags through an ignore stack. `xml_data()` assigns scalar values, path names, timestamps, checksums, flags, ids, offsets, sizes, and optional base64-decoded names into the active `xar_file` or `xattr`.
- After TOC parsing, `read_toc()` verifies uncompressed TOC size, validates the TOC checksum if present, establishes the heap base for later seeks, and resolves deferred hardlinks by connecting files that referenced a shared original id.
- Subsequent `xar_read_header()` calls pop the next file from the heap, skip metadata-only directory placeholders, copy metadata into an `archive_entry`, eagerly read and verify each xattr payload, and set up current-entry streaming state such as `entry_remaining`, `entry_size`, encoding, and checksum expectations.
- `xar_read_data()` lazily initializes decompression for the current file, repeatedly calls `rd_contents()` to read compressed bytes and produce output bytes, tracks both consumed compressed size and produced uncompressed offset, and verifies decompressed size and checksums at end-of-entry.
- `xar_read_data_skip()` consumes unread compressed data for the current entry, while `xar_cleanup()` tears down digest contexts, decompressor state, heap/file allocations, unknown-tag storage, and the reusable output buffer.

## Dependencies
- This file depends heavily on libarchive internals: generic read callbacks, `archive_entry` setters, archive strings, endian helpers, digest helpers, and locale conversion helpers.
- XML support is conditional and pluggable. It supports libxml2 `xmlTextReader`, Expat/BSDXML SAX-style parsing, or Windows XmlLite COM readers.
- Compression support requires zlib for TOC parsing and file payloads, with optional bzip2 and liblzma support for encoded entries and xattrs.
- Integrity checking relies on `archive_md5_*` and `archive_sha1_*` wrappers exposed through `archive_digest_private.h`.
- Platform-specific Windows COM support is compiled when `HAVE_XMLLITE_H` is defined.

## Integration points
- The format registers cleanly into libarchive's reader framework and emits ordinary `archive_entry` objects with metadata, file flags, xattrs, symlinks, hardlinks, device numbers, and streamed contents.
- XML TOC parsing normalizes several backend parsers into one format-neutral internal state machine, so the rest of the reader is insulated from the chosen XML library.
- Compression and checksum handling are shared by TOC, xattrs, and file contents through `rd_contents_init()` and `rd_contents()`.
- Hardlink reconstruction integrates parsed TOC link metadata into final `archive_entry` hardlink paths and link counts.

## Risks
- The reader has substantial compile-time feature coupling. Missing XML, digest, or compression components remove format support entirely or make some entry encodings fail at runtime.
- XML parsing is state-machine driven and broad in scope. Incorrect transitions in `xml_start()`, `xml_end()`, or `xml_data()` could silently mis-assign metadata across nested file/xattr elements.
- TOC and file integrity depend on multiple offset calculations: archive header size, heap base, TOC checksum location, per-file offsets, and optional seeking backward with `__archive_read_seek()`. Miscomputed offsets would corrupt all later reads.
- Compression handling is multi-backend and stateful. Reset/cleanup errors in zlib, bzip2, or lzma paths can surface as truncated output, checksum mismatches, or cleanup failures.
- The reader eagerly decompresses xattrs during header creation. A malformed archive can therefore fail before the caller starts reading file data.
- Unknown XML tags are tolerated through a stack, which improves forward compatibility but can also hide format variants that should perhaps be rejected more explicitly.
- Directory entries with only pathname and type are dropped intentionally, so callers do not see every TOC node if the node is treated as metadata-only structure.

## Test/build signals
- This unit has the strongest build gating of the three researched files. The top-level preprocessor split clearly signals that portability and dependency configuration are first-class concerns.
- The code contains dedicated error paths for truncated headers, unsupported header versions, TOC size mismatch, checksum failures, decompression failures, XML parser allocation failures, malformed link metadata, and unsupported compression styles, suggesting extensive negative-path expectations.
- Multiple XML back ends implement the same semantics, so behavior parity across libxml2, Expat/BSDXML, and XmlLite is an obvious compatibility surface.
- Multiple optional encodings (`NONE`, `GZIP`, `BZIP2`, `LZMA`, `XZ`) and checksum algorithms (`NONE`, `SHA1`, `MD5`) imply matrix-style coverage for both file contents and xattrs.
