# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_format_tar.c

## Purpose
This file implements libarchive's tar reader registration and the full read path for legacy tar, ustar, GNU tar, pax interchange headers, Solaris ACL extensions, AppleDouble macOS metadata entries, and several sparse-file encodings. It converts 512-byte tar records plus auxiliary extension bodies into `archive_entry` metadata and streamable file data for the generic `archive_read` framework.

## Important APIs/data structures
- `archive_read_support_format_tar()` and `archive_read_support_format_gnutar()` allocate `struct tar` state and register the format with `__archive_read_register_format()`.
- `struct tar` is the central per-reader state. It tracks deferred pathname/uname/gname/linkpath strings, charset conversion handles, current entry size/padding counters, sparse-map state, GNU sparse version markers, pax-derived size fields, and options such as `compat_2x`, `process_mac_extensions`, and `read_concatenated_archives`.
- `struct archive_entry_header_ustar` and `struct archive_entry_header_gnutar` model raw on-disk headers.
- `struct sparse_block` models sparse extents and holes. The reader stores a linked list in `tar->sparse_list` and exports non-hole spans through `archive_entry_sparse_add_entry()`.
- Main callbacks are `archive_read_format_tar_bid()`, `archive_read_format_tar_options()`, `archive_read_format_tar_read_header()`, `archive_read_format_tar_read_data()`, `archive_read_format_tar_skip()`, and `archive_read_format_tar_cleanup()`.
- Header parsers split by format and extension type: `header_old_tar()`, `header_ustar()`, `header_gnutar()`, `header_pax_extension()`, `header_pax_global()`, `header_Solaris_ACL()`, `header_gnu_longname()`, `header_gnu_longlink()`, and `header_volume()`.
- Numeric parsing and validation rely on `validate_number_field()`, `tar_atol()`, `tar_atol8()`, `tar_atol10()`, and `tar_atol256()`.
- Pax processing is concentrated in `pax_attribute()` plus helpers for ACLs, xattrs, time parsing, and Solaris sparse maps.

## Control flow
- Format detection starts in `archive_read_format_tar_bid()`. It reads one 512-byte block, accepts all-zero end markers, verifies checksums with `checksum()`, checks magic/version fields for ustar or GNU tar, validates the typeflag domain, and sanity-checks numeric fields.
- `archive_read_format_tar_read_header()` initializes per-entry defaults, resets sparse state, configures string conversion, and delegates the real parse to `tar_read_header()`.
- `tar_read_header()` loops over a sequence of extension headers until it reaches a concrete file header. It consumes special records such as pax `x`/`g`, GNU longname/longlink, GNU volume, and Solaris ACL entries before parsing the final regular header.
- The same loop also enforces sequencing rules. Duplicate `A`, `g`, `x`, or redundant longname/longlink headers raise warnings or fatal errors, null blocks terminate the archive unless concatenated-archive mode is enabled, and a bad checksum after important extension state becomes fatal.
- For final header interpretation, the code dispatches to GNU, ustar, or old-style tar parsing. `header_common()` then reconciles pax/GNU/SCHILY size overrides, sets file type and link behavior, normalizes hardlink semantics, and finalizes `entry_bytes_remaining`.
- Pax extension parsing reads the extension body incrementally, parses `<length> <key>=<value>\n` records, and lets `pax_attribute()` update the `archive_entry` or `struct tar` state. Some attributes are applied immediately, while pathname/uname/gname/linkpath are buffered until `hdrcharset` handling is known.
- Sparse handling has three paths: old GNU sparse blocks embedded in GNU headers, GNU pax sparse 0.0/0.1 maps, and GNU sparse 1.0 maps prepended to the file body. Solaris `SUN.holesdata` is also converted into the same sparse linked-list representation.
- `archive_read_format_tar_read_data()` streams file data span-by-span from the sparse list, skipping hole extents transparently and returning real data blocks with offsets. `archive_read_format_tar_skip()` consumes the remaining body plus block padding.

## Dependencies
- Core libarchive read plumbing: `__archive_read_register_format()`, `__archive_read_ahead()`, `__archive_read_consume()`, and `archive_set_error()`.
- `archive_entry` setters for metadata, links, sparse extents, xattrs, ACLs, mac metadata, and file flags.
- Charset conversion via `archive_string_conversion_from_charset()`, `archive_string_default_conversion_for_read()`, and `archive_entry_copy_*_l()` helpers.
- ACL parsing depends on private ACL interfaces from `archive_acl_private.h`, especially `archive_acl_from_text_l()` and `archive_acl_from_text_nl()`.
- The file uses `archive_string` utilities heavily for temporary buffers and deferred pax field application.
- Platform conditionals influence behavior, notably `HAVE_COPYFILE_H` enabling mac extension processing by default.

## Integration points
- The file is fully wired into libarchive's format-dispatch layer through the registered bid/header/data/skip/cleanup callbacks.
- It populates generic `archive_entry` objects consumed by later extraction, listing, or conversion code.
- Pax and GNU sparse metadata are normalized into libarchive's generic sparse-entry API, so later writers or extractors do not need tar-specific sparse parsing.
- Solaris ACL text and pax/vendor xattrs are translated into libarchive's generic ACL/xattr representations.
- Option handling exposes integration hooks for callers: `compat-2x`, `hdrcharset`, `mac-ext`, and `read_concatenated_archives`.

## Risks
- This reader accepts many historic tar variants, so correctness depends on layered heuristics. Hardlink size interpretation is explicitly heuristic when pax headers are absent.
- Extension bodies can be hostile. The file mitigates this with limits like `pathname_limit`, `sparse_map_limit`, `xattr_limit`, `acl_limit`, and `entry_limit`, but those limits are policy choices that can still reject unusual valid archives.
- Sparse parsing is complex and split across multiple vendor formats. Incorrect reconciliation of `GNU.sparse.size`, `GNU.sparse.realsize`, pax `size`, and SCHILY fields would corrupt offsets or exported size.
- Character-set conversion failures are downgraded to warnings in many metadata paths, so callers may receive partially decoded or fallback raw names.
- AppleDouble detection is name-based (`._*`) and the file itself notes this is brittle because ordinary files can match the heuristic.
- `archive_read_format_tar_read_header()` uses static fake inode/device counters, which the file comments as a concurrency/multi-archive design debt.

## Test/build signals
- Build gating is light compared with xar: this unit mainly depends on libarchive internals and standard headers, with optional macOS behavior behind `HAVE_COPYFILE_H`.
- The implementation contains many explicit error strings for malformed headers, truncated metadata, oversized pax bodies, invalid sparse maps, and checksum failures, which are strong indicators of intended negative-test coverage.
- The presence of multiple parser branches for old tar, ustar, GNU tar, pax, Solaris ACLs, AppleDouble, and several sparse encodings signals that meaningful validation should cover each variant separately.
- The compile-time `DONT_FAIL_ON_CRC_ERROR` path alters checksum behavior for fuzzing, which suggests this file is expected to participate in robustness or fuzz-style testing.
