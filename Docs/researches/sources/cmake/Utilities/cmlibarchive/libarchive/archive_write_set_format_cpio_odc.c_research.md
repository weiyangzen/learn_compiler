# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_format_cpio_odc.c

## Purpose
This file implements the POSIX odc cpio writer, the default cpio dialect in this libarchive subset.

## Important APIs/Data Structures
- `struct cpio`: remaining-byte tracker plus synthetic inode map and charset-conversion state.
- Field-offset constants describe the 76-byte ASCII-octal odc header layout.
- Public setter: `archive_write_set_format_cpio_odc`.
- Main callbacks: `archive_write_odc_options`, `archive_write_odc_header`, `archive_write_odc_data`, `archive_write_odc_finish_entry`, `archive_write_odc_close`, `archive_write_odc_free`.
- Helpers: `synthesize_ino_value`, `get_sconv`, `format_octal`, `format_octal_recursive`, `write_header`.

## Control Flow
- The setter replaces any previous format, allocates state, and marks the archive as `ARCHIVE_FORMAT_CPIO_POSIX`.
- `archive_write_odc_options` supports `hdrcharset`.
- `archive_write_odc_header` validates required type/path/size fields and delegates header assembly to `write_header`.
- `write_header` converts the pathname, synthesizes a compact inode number for hardlinks, fills the ASCII-octal header, zeroes file size for non-regular entries, emits symlink targets as bodies when present, writes the pathname, and tracks remaining payload bytes.
- `archive_write_odc_data` clips writes to the remaining size.
- `archive_write_odc_finish_entry` null-fills any unwritten tail.
- `archive_write_odc_close` appends the `TRAILER!!!` terminator entry.

## Dependencies
- Libarchive entry, locale, and writer-private helpers.
- Optional Windows pathname normalization for consistent slash behavior.

## Integration Points
- This implementation is used directly by the `odc` setter and indirectly by the generic `cpio` wrapper.
- Like the binary writer, hardlink preservation depends on synthetic inode mapping because odc fields are too small for native modern inode values.

## Risks
- The inode map still ignores device numbers, a limitation explicitly noted in the code.
- Octal fields are narrow, so large sizes or metadata values can overflow into warnings or failures.
- Because generic “cpio” dispatch points here, regressions affect the default cpio output path broadly.

## Test/Build Signals
- Important cases include hardlink identity reuse, symlink-body emission, octal overflow, `hdrcharset` handling, trailer generation, and parity with the generic `archive_write_set_format_cpio` wrapper.
