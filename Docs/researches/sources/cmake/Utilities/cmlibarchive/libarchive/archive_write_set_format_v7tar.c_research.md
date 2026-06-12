# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_format_v7tar.c

## Purpose

This file implements classic pre-POSIX tar writing (`ARCHIVE_FORMAT_TAR`, labeled `tar (non-POSIX)`). It is structurally similar to the ustar writer but targets the older v7 header layout, which lacks the ustar prefix, uname/gname, and device-extension fields.

## Important APIs/Data Structures

- `struct v7tar`: mirrors the ustar writer state with payload counters plus optional/default string conversion pointers.
- `template_header[]`: initialized 512-byte v7 tar header image.
- `archive_write_set_format_v7tar()`: installs the writer and verifies the header template size.
- `archive_write_v7tar_options()`: handles `hdrcharset`.
- `archive_write_v7tar_header()`: normalizes directory pathnames, optionally rewrites Windows separators, formats the header, writes it, and initializes body counters.
- `format_header_v7tar()`: v7-specific 512-byte header formatter.
- `format_number()`, `format_octal()`, `format_256()`: shared numeric encoding strategy reused from the ustar implementation pattern.
- `archive_write_v7tar_data()`, `archive_write_v7tar_finish_entry()`, `archive_write_v7tar_close()`: stream data, pad entries, and emit the two zero end blocks.

## Control Flow

1. `archive_write_set_format_v7tar()` validates the archive state, frees any previous format, checks `template_header`, allocates state, and registers callbacks.
2. `archive_write_v7tar_options()` may install a specific header charset conversion.
3. `archive_write_v7tar_header()` resolves the conversion, checks for a pathname, forces zero size for links and non-regular types, and ensures directory names end with `/`.
4. Windows builds optionally clone the entry with POSIX path separators.
5. `format_header_v7tar()` fills the v7 header fields:
   - pathname must fit the single 100-byte name field
   - link target may set the tar typeflag to hardlink or symlink
   - mode/uid/gid/size/mtime use octal or non-strict numeric encodings
   - only regular files, directories, hardlinks, and symlinks are materially supported
6. The header is emitted, then entry byte counters and block padding are initialized.
7. Data writes are clamped to the remaining byte count.
8. `finish_entry` writes trailing null bytes for any unwritten data plus the 512-byte alignment padding.
9. `close` writes the standard tar two-block terminator.

## Dependencies

- libarchive core write APIs from `archive.h`, `archive_entry.h`, `archive_private.h`, `archive_write_private.h`
- charset conversion support through `archive_entry_locale.h`
- internal unsupported-filetype helper from `archive_write_set_format_private.h`
- platform-specific separator handling under `_WIN32`

## Integration Points

- Shares the same high-level writer lifecycle as `ustar`, so higher archive-write code can switch between the two tar variants through callback registration alone.
- Uses the same `archive_entry_*_l()` conversion APIs and `archive_set_error()` reporting conventions as the ustar implementation.
- Writes the same two-zero-block tar trailer, making it interchangeable with generic tar end-of-archive handling expectations.

## Risks

- Pathname support is materially weaker than ustar because there is no prefix field; any name beyond the 100-byte field fails.
- Metadata support is narrower: no uname/gname fields, no explicit device major/minor storage, and fewer supported typeflags.
- Non-strict numeric encoding improves compatibility for large values but can still produce archives unreadable by very old consumers.
- Like ustar, header processing mutates directory pathnames to append `/`.

## Test/Build Signals

- Template-size verification is the primary build-time integrity check.
- Coverage should include overlength pathnames, overlength link targets, symlink/hardlink cases, numeric overflow paths, and directory normalization.
- Close should write exactly two 512-byte null blocks.
- Because v7 support is intentionally narrower than ustar, unsupported file-type tests are an important regression signal.
