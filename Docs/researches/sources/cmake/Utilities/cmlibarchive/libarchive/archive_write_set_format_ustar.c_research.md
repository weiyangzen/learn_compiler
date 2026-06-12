# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_format_ustar.c

## Purpose

This file implements POSIX `ustar` archive writing. It formats 512-byte tar headers, applies pathname and numeric-field rules for the POSIX ustar layout, manages entry body padding, and exposes `__archive_write_format_header_ustar()` so other tar-family writers can reuse the same header formatter.

## Important APIs/Data Structures

- `struct ustar`: per-writer state tracking `entry_bytes_remaining`, `entry_padding`, optional user-selected string conversion `opt_sconv`, lazily initialized default conversion `sconv_default`, and a flag recording that default initialization occurred.
- `template_header[]`: canonical 512-byte initialized header block containing the ustar signature and field terminators.
- `archive_write_set_format_ustar()`: registers the ustar writer and validates the template size.
- `archive_write_ustar_options()`: currently handles `hdrcharset`.
- `archive_write_ustar_header()`: normalizes directories, applies Windows path conversion if needed, calls the shared header formatter, writes the 512-byte header, and initializes body accounting.
- `__archive_write_format_header_ustar()`: core formatter for name, link, owner/group, device, numeric, typeflag, and checksum fields.
- `format_number()`, `format_octal()`, `format_256()`: numeric encoders supporting strict POSIX octal and non-strict extensions.
- `archive_write_ustar_data()`, `archive_write_ustar_finish_entry()`, `archive_write_ustar_close()`: body emission and block padding.

## Control Flow

1. `archive_write_set_format_ustar()` checks archive state, unregisters any prior format, verifies `template_header` is exactly 512 bytes, allocates `struct ustar`, and installs callbacks.
2. Optional `hdrcharset` processing configures the string conversion used for header-visible text fields.
3. `archive_write_ustar_header()` resolves the string conversion, validates that the entry has a pathname, forces zero size for non-regulars and links, and ensures directories end with `/`.
4. On Windows builds, path separators are normalized through `__la_win_entry_in_posix_pathseparator()`.
5. `__archive_write_format_header_ustar()` copies the template, translates pathname/link/uname/gname fields through the selected conversion, splits long pathnames across name/prefix when possible, formats numeric fields, selects the typeflag, and computes the header checksum.
6. The formatted 512-byte header is emitted with `__archive_write_output()`, then `entry_bytes_remaining` and `entry_padding` are initialized from the effective stored size.
7. `archive_write_ustar_data()` clamps writes to the remaining payload.
8. `archive_write_ustar_finish_entry()` writes any unwritten body remainder plus zero padding to reach a 512-byte boundary.
9. `archive_write_ustar_close()` writes the standard two all-zero tar end blocks.

## Dependencies

- libarchive interfaces: `archive.h`, `archive_entry.h`, `archive_private.h`, `archive_write_private.h`
- entry locale/charset support: `archive_entry_locale.h`
- internal unsupported-type helper: `archive_write_set_format_private.h`
- platform-dependent Windows pathname helpers referenced under `_WIN32`

## Integration Points

- Other tar-family writers in this subset, especially `pax`, call `__archive_write_format_header_ustar()` instead of reimplementing ustar encoding.
- The file consumes `archive_entry_*_l()` accessors so pathname, linkname, uname, and gname conversion is delegated to libarchive's string-conversion subsystem.
- Entry sizes are rewritten in-place for some file types, so callers observing the `archive_entry` after header processing see the normalized tar-compatible representation.
- Error reporting is standardized through `archive_set_error()` and the private unsupported-filetype helper.

## Risks

- Strict ustar pathname rules are tight: names that cannot fit the `prefix` + `name` split fail.
- Charset conversion can downgrade to warnings or failures depending on what data is available and whether a fallback multibyte pathname exists.
- Numeric fields rely on non-strict extensions for large values when reused elsewhere; in strict mode, oversize values fail.
- Directory pathname normalization mutates the entry by appending `/`, which is correct for tar semantics but visible to callers.

## Test/Build Signals

- Build-time sanity check `sizeof(template_header) == 512` prevents silent header corruption.
- Coverage should include long pathnames, long linknames, large numeric fields, device nodes, charset conversion failures, and Windows path normalization.
- A successful close must append exactly two 512-byte zero blocks.
- `finish_entry` should emit both unwritten payload remainder and trailing zero padding, making truncated-write scenarios important to verify.
