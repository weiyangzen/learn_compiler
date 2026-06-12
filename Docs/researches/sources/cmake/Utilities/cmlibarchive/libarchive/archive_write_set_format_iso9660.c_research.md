# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_format_iso9660.c

## Purpose
This file implements libarchive's ISO9660 image writer. It accumulates archive entries into an in-memory directory tree plus a temporary file of payload data, then emits a complete ISO image with primary descriptors, optional Joliet and Rock Ridge metadata, El Torito boot support, and optional zisofs compression handling.

## Important APIs/data structures
- `archive_write_set_format_iso9660(struct archive *)`: allocates `struct iso9660`, initializes defaults and root directory state, and installs the ISO writer callback table.
- `struct iso9660`: master writer state. It tracks pending entry ingestion, temporary-file buffering, volume descriptor metadata, primary and Joliet directory trees, hardlink/index structures, El Torito state, Rock Ridge placement, and optional zisofs compressor/decompressor state.
- `struct isofile`: per-input-file state tying an `archive_entry` to normalized names, symlink text, content extents, hardlink relations, and optional zisofs metadata.
- `struct isoent`: tree node used for directory hierarchy, path table membership, sorted children, ISO/Joliet identifiers, Rock Ridge relocation state, and overflow extra-record storage.
- `struct iso_option`: parsed option set controlling ISO level, Joliet, Rock Ridge, depth limits, padding, volume metadata, boot behavior, and zisofs.
- Entry-path callbacks: `iso9660_write_header`, `iso9660_write_data`, `iso9660_finish_entry`.
- Finalization callbacks: `iso9660_close`, `iso9660_free`.
- Tree/layout helpers: `isoent_tree`, `isoent_make_path_table`, `isoent_setup_directory_location`, `isoent_setup_file_location`.
- Serialization helpers: `write_VD`, `write_path_table`, `write_directory_descriptors`, `write_file_descriptors`, `write_rr_ER`, `write_information_block`.
- Compression helpers: `zisofs_init`, `zisofs_write_to_temp`, `zisofs_finish_entry`, `zisofs_rewind_boot_file`.

## Control flow
1. `archive_write_set_format_iso9660` initializes defaults, root directory state, archive strings, optional Joliet converters, hardlink tracking, boot settings, and write-buffer bookkeeping.
2. `iso9660_options` parses per-format options such as `iso-level`, `joliet`, `rockridge`, `volume-id`, `boot*`, `pad`, and `zisofs`, with range checking for numeric inputs and compile-time rejection of unsupported zlib-dependent features.
3. For each entry, `iso9660_write_header` rejects unsupported symlink cases when Rock Ridge is disabled, screens oversized regular files unless ISO level 3+ allows multi-extent, clones the incoming `archive_entry` into an `isofile`, normalizes path components via `isofile_gen_utility_names`, inserts the node into the primary tree through `isoent_tree`, and prepares a temp-file content slot for regular files.
4. `iso9660_write_data` streams regular-file bytes into the temporary file through `write_iso9660_data`, which can split content into multiple extents, route data through zisofs compression, and maintain 2048-byte logical-block alignment.
5. `iso9660_finish_entry` fills missing bytes with NULs if the caller under-delivered, finalizes zisofs headers when active, pads the last extent to a full logical block, computes block counts, and appends the file to `data_file_list`.
6. `iso9660_close` flushes buffered temp data, timestamps the image, optionally locates and prepares an El Torito boot image/catalog, optionally clones the tree for Joliet, then builds path tables and sorted identifiers with `isoent_make_path_table`.
7. `isoent_make_path_table` collects directory nodes by depth, optionally performs Rock Ridge `rr_moved` relocation for overly deep trees, resolves hardlinks, generates ISO9660 or UCS-2 identifiers, sorts directory contents, assigns directory numbers, and computes path table sizes.
8. `iso9660_close` then computes exact block layout for system area, volume descriptors, path tables, directory records, Rock Ridge ER block, and file contents. It patches boot info if requested.
9. After switching the writer buffer from temp-file mode to output-stream mode, `iso9660_close` emits the full image in order: system area, primary descriptor, optional boot descriptor, optional enhanced descriptor for level 4, optional Joliet descriptor, descriptor terminator, non-ISO info block, path tables, directory descriptors, optional RRIP ER block, file contents, and optional end padding.
10. `iso9660_free` closes the temp file, tears down zisofs state, frees both directory trees and path tables, releases hardlink structures and archive strings, and clears `a->format_data`.

## Dependencies
- Core libarchive types and helpers from `archive.h`, `archive_entry.h`, `archive_private.h`, `archive_write_private.h`, `archive_endian.h`, and `archive_rb.h`.
- Charset conversion helpers from `archive_entry_locale.h` for UTF-16BE Joliet name generation.
- System APIs for temp files, read/write/lseek, timestamps, and optional `uname`.
- Optional zlib integration through `cm3p/zlib.h` when `HAVE_ZLIB_H` is enabled.

## Integration points
- The writer integrates with libarchive's generic write pipeline via callback slots on `struct archive_write`.
- Incoming `archive_entry` values are cloned into `isofile` objects, then normalized into one or two namespace views: primary ISO9660 and optional Joliet.
- Rock Ridge integration is encoded inside directory records via `set_directory_record_rr`, including `SP`, `RR`, `NM`, `PX`, `SL`, `TF`, `RE`, `PL`, `CL`, `PN`, `ZF`, and `CE` records.
- El Torito support integrates by locating a user-selected boot image inside the same tree, synthesizing a boot catalog file entry, and optionally patching boot-information bytes directly in the temp file.
- Hardlink integration spans ingestion and final layout: `isofile_register_hardlink` collects candidates in an RB tree, and `isofile_connect_hardlink_files` later assigns shared extents and corrected link counts.
- zisofs integration affects both write-time compression and boot-time repair: compressed regular files can carry RRIP `ZF` metadata, but boot images are decompressed back to plain extents before final layout if needed.

## Risks
- This file is state-heavy and mutation-heavy: `struct iso9660`, `isofile`, and `isoent` are updated across ingestion, tree repair, sorting, block assignment, and final emission, so ordering bugs are plausible.
- Path normalization is aggressive. Leading `/`, `./`, `../`, duplicate separators, and trailing `/.` or `/..` segments are rewritten, which can collapse distinct caller paths into the same ISO node.
- Duplicate pathnames replace prior nodes if file type matches; that swap behavior can silently discard earlier metadata/content in favor of the later entry.
- Depth handling is subtle. Without Rock Ridge, deep directories may only surface as a late `ARCHIVE_WARN`; with Rock Ridge, directories can be relocated into `rr_moved`, changing visible layout.
- Symlinks are only preserved when Rock Ridge is enabled. Otherwise the file returns a warning and drops them.
- Joliet path generation can fail hard when UTF-16BE conversion fails or when full path length exceeds 240 bytes.
- Multi-extent handling depends on file sizes approaching the 4 GiB boundary; incorrect extent accounting would corrupt directory records or payload placement.
- zisofs behavior is conditional and complex: compression is skipped for some files, already-zisofs files are detected heuristically, and boot images may need decompression rewrites. That path combines temp-file seeking, buffer offset rewrites, and zlib streaming.
- Boot support mutates content after initial staging by synthesizing `boot.catalog` and optionally patching bytes inside the boot image, so layout assumptions must stay consistent with later extent assignment.

## Test/build signals
- Strong compile-time feature branching exists for `_WIN32`, `__CYGWIN__`, `HAVE_ZLIB_H`, and various libc time APIs; successful coverage requires multiple platform/build configurations.
- Error handling uses the full libarchive status ladder (`ARCHIVE_OK`, `ARCHIVE_WARN`, `ARCHIVE_FAILED`, `ARCHIVE_FATAL`), which is a signal that callers should expect recoverable conditions such as ignored symlinks, deep-directory warnings, or non-fatal option mismatches.
- The file contains internal consistency checks and comments that point to expected runtime signals: path table directory count overflow, Joliet 240-byte path violations, boot image size mismatches, invalid zisofs headers/block pointers, and temp-file I/O failures.
- There is no inline unit-test harness, so meaningful validation would come from end-to-end builds that exercise plain ISO output, Rock Ridge, Joliet, El Torito, hardlinks, deep trees, multi-extent files, and both zlib-enabled and zlib-disabled builds.
