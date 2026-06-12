# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_format_iso9660.c

## Purpose
This file implements libarchive's ISO9660 reader, including plain ISO9660, Joliet filename extensions, Rock Ridge metadata/path extensions, multi-extent files, hardlink reconstruction, and optional zisofs decompression. Its main job is to scan volume descriptors, build an in-memory model of directory records, and then emit entries in a stream-friendly order that works with libarchive's single-pass read API.

## Important APIs/data structures
- Registration and top-level callbacks:
  - `archive_read_support_format_iso9660(struct archive *)`
  - `archive_read_format_iso9660_bid`
  - `archive_read_format_iso9660_options`
  - `archive_read_format_iso9660_read_header`
  - `archive_read_format_iso9660_read_data`
  - `archive_read_format_iso9660_read_data_skip`
  - `archive_read_format_iso9660_cleanup`
- Key state structures:
  - `struct iso9660`: per-reader state. Tracks descriptor findings, options, current stream position, pending/cached entries, Rock Ridge continuation state, previous pathname for hardlink reconstruction, and zisofs decode state.
  - `struct file_info`: normalized in-memory view of one directory record. Stores parent linkage, offsets, size, mode, uid/gid, timestamps, symlink/hardlink identity, Rock Ridge flags (`re`, `cl_offset`, `rr_moved`, descendants), Joliet UTF-16 names, and multi-extent content chains.
  - `struct content`: linked list for multi-extent file segments.
  - `struct heap_queue`: min-heap used to keep pending entries ordered by on-disk position.
  - `struct zisofs`: optional zlib-backed state for paged compressed ISO files.
- Important helpers:
  - Descriptor validators: `isPVD`, `isSVD`, `isJolietSVD`, `isEVD`, `isBootRecord`, `isVolumePartition`, `isVDSetTerminator`.
  - Directory/model construction: `choose_volume`, `read_children`, `parse_file_info`, `parse_rockridge`, `register_CE`, `read_CE`, `register_file`.
  - Entry ordering: `next_entry_seek`, `next_cache_entry`, `heap_add_entry`, `heap_get_entry`, `cache_add_entry`, `re_add_entry`, `rede_add_entry`.
  - Path materialization: `build_pathname`, `build_pathname_utf16be`.

## Control flow
Registration allocates `struct iso9660`, enables Joliet and Rock Ridge support by default, initializes queue heads, and registers the format.

The bid phase reads past the 32 KiB system area and scans up to eight logical blocks of volume descriptors. It validates the `CD001` signature, records primary and supplementary descriptor locations, and returns a strong bid only if it has both a Primary Volume Descriptor and a Volume Descriptor Set Terminator.

On the first header request, `archive_read_format_iso9660_read_header` calls `choose_volume`. That routine prefers the primary descriptor, but may switch to Joliet when Rock Ridge is absent and Joliet is available. It reads the root directory record, parses it with `parse_file_info`, and seeds the pending-entry heap.

`parse_file_info` is the core normalization step. It validates directory-record lengths and extents, rejects directory loops, copies names in ISO or UTF-16BE form, sets baseline type/timestamps/serial number data, and then optionally overlays Rock Ridge metadata. Rock Ridge parsing handles:
- `SP` to enable SUSP parsing,
- `NM` for alternate names,
- `SL` for symlink assembly,
- `TF` for timestamp overrides,
- `PX` for POSIX mode/nlink/uid/gid/inode,
- `PN` for device numbers,
- `CL`/`RE` and `rr_moved` bookkeeping for relocated directories,
- `CE` continuation records,
- `ZF` for zisofs markers.

After the root is seeded, each header request goes through `next_entry_seek`. That pulls the next usable entry from `next_cache_entry`, which may:
- pop the earliest pending item from the heap,
- expand directory children on demand,
- defer or reconnect Rock Ridge relocated directories,
- group files sharing the same serial number so they can be emitted as hardlinks with corrected `nlinks`.

Once an entry is chosen, `archive_read_format_iso9660_read_header` constructs the pathname, fills the `archive_entry`, checks for out-of-order extents, initializes zisofs state if needed, and handles directories, symlinks, hardlinks, and multi-extent regular files.

Data reads use `archive_read_format_iso9660_read_data`. For normal files it exposes the underlying bytes directly via `__archive_read_ahead` and tracks consumption with `entry_bytes_unconsumed`. For multi-extent files it advances across `struct content` segments. For zisofs entries it routes through `zisofs_read_data`, which validates the compressed header, loads block pointers, inflates one block at a time with zlib, and exposes uncompressed blocks as sparse-aware output offsets.

Cleanup releases all registered `file_info` objects and their extent chains, path buffers, pending heap storage, Rock Ridge continuation buffers, and zlib buffers.

## Dependencies
- Standard C and platform headers: `errno.h`, `stdio.h`, `stdlib.h`, `string.h`, `time.h`.
- Optional zlib path guarded by `HAVE_ZLIB_H`, using `cm3p/zlib.h`.
- Libarchive internals:
  - byte decoding via `archive_endian.h`,
  - locale conversion via `archive_entry_locale.h`,
  - string helpers via `archive_string.h`,
  - reader internals via `archive_read_private.h`.
- External integration inside libarchive:
  - `archive_string_conversion_from_charset` for UTF-16BE to locale conversion,
  - `archive_entry_*` setters for metadata emission,
  - `__archive_read_ahead`, `__archive_read_consume`, `__archive_read_seek` for stream positioning.

## Integration points
- Participates in the generic format-bidding system and publishes options:
  - `joliet=off|ignore|disable|0`
  - `rockridge` toggle via presence/absence of value
- Produces libarchive-visible formats:
  - `ARCHIVE_FORMAT_ISO9660`
  - `ARCHIVE_FORMAT_ISO9660_ROCKRIDGE`
- Bridges on-disk ISO metadata into portable `archive_entry` objects, including locale-converted pathnames and POSIX-like metadata synthesized from Rock Ridge.
- Relies on the common reader core for forward scanning and opportunistic backward seek when the input supports it.

## Risks
- This is a high-complexity parser with many format-specific state transitions. The Rock Ridge relocation logic around `CL`, `RE`, `rr_moved`, and deferred descendant exposure is particularly easy to regress.
- Correctness depends on careful validation of record lengths, extents, and continuation records. A missed bound check would matter because the code walks raw on-disk descriptor bytes extensively.
- Entry ordering is optimized for streaming, not for preserving directory declaration order. Hardlink grouping and relocated-directory exposure can change emission order in subtle ways.
- Non-seekable inputs are explicitly degraded: if a later directory refers to an earlier file body, the code may emit warnings or convert duplicates to hardlinks rather than reread data.
- zisofs support is compile-time optional. When the marker exists but zlib support is absent, reads fail with `ARCHIVE_FAILED`.
- Path building is recursive. It guards against pathological depth (`>1000` for plain names), but any future change that weakens those guards could reintroduce loop or stack-depth problems.

## Test/build signals
- Strong compile-time signaling exists:
  - `#error` validates PVD layout constants.
  - `HAVE_ZLIB_H` gates decompression support and alternate failure behavior.
- The file has many internal sanity failures that convert malformed media into `ARCHIVE_FATAL` or `ARCHIVE_WARN`; targeted tests should exercise those paths.
- Important behavioral test areas:
  - plain ISO9660 root and nested directories,
  - Joliet-only names and UTF-16BE conversion failures,
  - Rock Ridge `NM`, `SL`, `TF`, `PX`, `PN`, `CL`, `RE`, `CE`, and `rr_moved`,
  - hardlink grouping by serial number,
  - multi-extent files,
  - out-of-order extents on seekable and non-seekable streams,
  - zisofs success and no-zlib failure mode,
  - malformed directory record lengths and invalid extent bounds.
