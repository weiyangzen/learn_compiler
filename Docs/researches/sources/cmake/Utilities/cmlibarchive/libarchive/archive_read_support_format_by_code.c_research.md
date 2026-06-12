# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_format_by_code.c

## Purpose
This file implements selective format enablement by dispatching a numeric archive format code to the matching `archive_read_support_format_*` registration function. It is the targeted alternative to the "enable all formats" helper.

## Important APIs and data structures
- `archive_read_support_format_by_code(struct archive *a, int format_code)`: public dispatcher.
- `ARCHIVE_FORMAT_BASE_MASK`: used to normalize subtype-rich format codes to a base format family before dispatch.
- `archive_check_magic(...)`: enforces a read archive in `ARCHIVE_STATE_NEW`.
- `archive_set_error(...)`: reports programmer misuse when the code is unknown.

There are no local data structures; the file is just a switch-based dispatcher over the public registration surface.

## Control flow
1. Validate the archive handle and state.
2. Mask the requested code with `ARCHIVE_FORMAT_BASE_MASK`.
3. Switch over the base code and call the matching format registration routine.
4. If no case matches, raise `ARCHIVE_ERRNO_PROGRAMMER` and return `ARCHIVE_FATAL`.

The dispatch covers 7zip, ar, cab, cpio, empty, iso9660, lha, mtree, rar, rar5, raw, tar, warc, xar, and zip.

## Dependencies
- Internal headers: `archive_platform.h`, `archive.h`, `archive_private.h`.
- Link-time dependency on all format registration functions referenced in the switch.
- Shared format-code definitions from libarchive headers.

## Integration points
- Lets higher-level code enable only the format family it already knows or expects.
- Preserves the per-format return code instead of suppressing warnings the way `archive_read_support_format_all()` does.
- Relies on the format code namespace staying synchronized with the switch.

## Risks
- Any new archive format added to libarchive must also be added here or callers using numeric dispatch will fail with `ARCHIVE_FATAL`.
- Masking to the base format intentionally discards variant detail; that is correct for registration, but callers must not expect subtype-sensitive behavior here.
- Invalid codes are treated as programmer error, so misuse fails hard rather than degrading gracefully.

## Test/build signals
- No conditional compilation is present in this file; build success requires all referenced registration functions to exist in the linked libarchive subset.
- A focused test signal is that each supported `ARCHIVE_FORMAT_*` base code returns the same result as calling the corresponding registration function directly.
- Negative-path coverage should verify that an unknown code sets `ARCHIVE_ERRNO_PROGRAMMER` and returns `ARCHIVE_FATAL`.
