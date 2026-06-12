# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_format_cpio_newc.c

## Purpose
This file implements the SVR4 `newc` cpio writer, which uses fixed-width ASCII hex headers and 4-byte alignment.

## Important APIs/Data Structures
- `struct cpio`: tracks remaining bytes, post-body padding, and optional/default pathname conversion state.
- Fixed-field constants like `c_magic_offset`, `c_filesize_size`, and `c_header_size` describe the 110-byte header layout.
- Public setter: `archive_write_set_format_cpio_newc`.
- Main callbacks: `archive_write_newc_options`, `archive_write_newc_header`, `archive_write_newc_data`, `archive_write_newc_finish_entry`, `archive_write_newc_close`, `archive_write_newc_free`.
- Helpers: `format_hex`, `format_hex_recursive`, `get_sconv`, `write_header`, `PAD4`.

## Control Flow
- The setter allocates state, installs callbacks, and tags the archive as `ARCHIVE_FORMAT_CPIO_SVR4_NOCRC`.
- Options currently only expose `hdrcharset`.
- `archive_write_newc_header` validates required file type/path/size information, allowing hardlinks to omit size because the body can be suppressed.
- `write_header` converts the pathname, fills the ASCII-hex header fields, truncation-warns on oversized inode values, stores non-regular files as zero-sized, emits symlink targets as entry bodies, writes pathname and alignment padding, and records remaining payload plus body padding.
- `archive_write_newc_data` streams at most the remaining payload.
- `archive_write_newc_finish_entry` writes the leftover payload padding.
- `archive_write_newc_close` writes the `TRAILER!!!` terminator.

## Dependencies
- Libarchive entry/locale APIs and internal output helpers.
- Optional Windows pathname normalization for slash conversion.

## Integration Points
- Name-based and numeric format dispatchers select this file for `newc` and SVR4-no-CRC cpio.
- The implementation relies on the shared writer pipeline for actual byte emission and on higher-level callers to provide consistent hardlink metadata.

## Risks
- 32-bit field limits still exist even though the format is more flexible than binary cpio; large file sizes and inodes can still truncate or fail.
- Symlink handling depends on successful linkname conversion and encodes the target as file data, which is format-specific and easy to break if callers mutate entry state unexpectedly.

## Test/Build Signals
- Coverage should include exact 4-byte padding behavior, symlink payload encoding, hardlinks without size, inode truncation warnings, trailer creation, and `hdrcharset` conversion edge cases.
