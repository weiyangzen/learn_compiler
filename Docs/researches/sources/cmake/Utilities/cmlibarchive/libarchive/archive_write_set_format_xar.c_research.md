# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_format_xar.c

## Purpose
This file implements libarchive's XAR writer. It registers the `xar` output format, accepts format-specific options, stages file payloads and extended attributes in a temporary file, builds the XAR table of contents as XML, compresses that TOC, and finally emits the XAR header, TOC, checksum area, and archived payloads in the on-disk order XAR expects.

## Important APIs/Data Structures
- `archive_write_set_format_xar(struct archive *)`: allocates and installs the XAR writer vtable on `struct archive_write`.
- `xar_options(...)`: handles writer options including `checksum`, `toc-checksum`, `compression`, `compression-level`, and `threads`.
- `xar_write_header`, `xar_write_data`, `xar_finish_entry`, `xar_close`, `xar_free`: the writer lifecycle callbacks exposed through `archive_write_private.h`.
- `struct xar`: writer-global state. It tracks the temporary file descriptor and offset, current file, directory tree, selected checksum/compression settings, compression stream, UTF-8 string conversion handle, TOC heap metadata, and a shared output buffer.
- `struct file`: normalized entry metadata for tree construction. It owns the cloned `archive_entry`, child/sibling links, parent pointer, basename/parentdir/symlink/script strings, xattr heap list, and main file payload heap metadata.
- `struct heap_data`: describes a staged payload region in the temp file, including archive offset, archived length, original size, compression type, and archived/extracted checksums.
- `struct hardlink`: red-black-tree node used to coalesce and later reconnect files that share link counts.
- `struct la_zstream`: abstract compression adapter used to unify gzip, bzip2, lzma, and xz encoders behind `code`/`end` callbacks.
- XML helpers: `xml_writer_*`, `make_toc`, `make_file_entry`, `xmlwrite_*` convert the in-memory file tree to the XAR TOC schema.

## Control Flow
1. `archive_write_set_format_xar` validates writer state, tears down any previous format, allocates `struct xar`, creates a virtual root directory, initializes file and hardlink registries, and installs callback pointers on `struct archive_write`.
2. `xar_options` updates writer defaults before entries are written. Unsupported compression algorithms are rejected based on compile-time feature macros.
3. `xar_write_header` lazily acquires a UTF-8 string converter, clones and normalizes the incoming `archive_entry`, builds or reuses directory nodes via `file_tree`, creates the temporary file on first data-bearing entry, saves xattrs for non-hardlink payload owners, and initializes checksumming plus compression state for regular files.
4. `xar_write_data` caps writes to `bytes_remaining`, optionally records a script interpreter from a shebang on non-Windows platforms, updates extracted checksums, compresses data if needed, updates archived checksums on compressed output, and appends staged bytes to the temp file.
5. `xar_finish_entry` zero-fills unwritten tails with `a->nulls`, finalizes archived and extracted checksums, and clears `cur_file`.
6. `xar_close` skips empty archives, remembers the length of staged payload data, connects hardlink records, calls `make_toc`, writes the fixed-size XAR header into the output buffer, copies compressed TOC bytes and TOC checksum bytes from staging, then copies all staged xattrs and file contents after them.
7. `xar_free` closes the temp file, frees strings/tree registries, ends any active compression stream, and releases `struct xar`.

## Dependencies
- Core libarchive writer interfaces: `archive_write_private.h`, `archive_private.h`, `archive.h`.
- Metadata and path conversion: `archive_entry.h`, `archive_entry_locale.h`, `archive_string.h`, `archive_string_conversion_to_charset`.
- Checksums and crypto-ish digests: `archive_digest_private.h`; optional MD5/SHA1 support gated by `ARCHIVE_HAS_MD5` and `ARCHIVE_HAS_SHA1`.
- Compression backends: zlib, bzip2, and liblzma behind `HAVE_ZLIB_H`, `HAVE_BZLIB_H`, `HAVE_LZMA_H`, and `HAVE_LZMA_STREAM_ENCODER_MT`.
- XML backend abstraction: libxml2 xmlwriter or Windows XmlLite, selected by `XAR_WRITER_HAS_XML`.
- OS services: temp files, `lseek`, `read`, `write`, time conversion, and path handling.
- Tree bookkeeping: `archive_rb.h` for directory and hardlink lookups.

## Integration Points
- This module plugs into the generic `archive_write_*` pipeline via the format callback table.
- It relies on common option dispatch so callers can set XAR options through `archive_write_set_option(s)`.
- It consumes `archive_entry` objects from higher-level callers and writes bytes using `__archive_write_output`.
- String conversion integrates with libarchive's locale/charset infrastructure and emits UTF-8 TOC content.
- Xattr handling and hardlink reconstruction feed directly into TOC generation, so read-side XAR consumers depend on this metadata layout matching the XAR schema.

## Risks
- The implementation stages all payload data in a temp file before final emission, which increases disk usage and makes large archives sensitive to temp-file creation, seek, read, and write failures.
- `xar_close` returns `ARCHIVE_OK` without writing anything when the root has no children, so empty-archive behavior depends on callers tolerating a zero-byte result.
- Compression support is heavily feature-gated; user-selected algorithms may fail at runtime on builds lacking the corresponding library.
- The TOC writer is complex and schema-specific. Bugs in path normalization, hardlink association, xattr ordering, or XML emission can produce structurally valid but semantically wrong archives.
- Shebang detection only looks at the first written chunk of a file and only on non-Windows builds, so interpreter metadata can be absent if the first call to `xar_write_data` is too small or delayed.
- `xar_free` unconditionally calls `compression_end` on the shared stream, so partial initialization or backend mismatch must remain safe.

## Test/Build Signals
- Positive build signals are the compile-time probes for XML (`HAVE_LIBXML_XMLWRITER_H` or Windows XmlLite) and compression libraries (`HAVE_ZLIB_H`, `HAVE_BZLIB_H`, `HAVE_LZMA_H`).
- `HAVE_LZMA_STREAM_ENCODER_MT` and `lzma_cputhreads()` affect the `threads=0` option path and are a clear signal that multithreaded XZ output is intended to be exercised.
- Fail-fast option validation for unknown checksum/compression names and illegal numeric values gives direct behavioral hooks for unit tests.
- Runtime signals of success are a populated temp file, a generated TOC heap with checksum metadata, and a final header whose checksum algorithm field matches `xar->toc.a_sum.alg`.
