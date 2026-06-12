# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_format_private.h

## Purpose

This private header is the minimal shared contract used by libarchive's archive-write format implementations when they need to reject an unsupported `archive_entry` file type in a consistent way. It exists to centralize one internal helper declaration rather than duplicating a private prototype across each writer.

## Important APIs/Data Structures

- `__archive_write_entry_filetype_unsupported(struct archive *a, struct archive_entry *entry, const char *format)`: internal error-reporting helper used by format writers such as `pax`, `ustar`, `v7tar`, `shar`, and `warc` when an entry cannot be represented by that format.
- The header depends only on forward-visible libarchive core types from `archive.h` and `archive_entry.h`; it defines no structs, enums, or macros beyond the include guard.

## Control Flow

There is no runtime control flow in the header itself. Its effect is compile-time:

- enforce internal-only usage with `__LIBARCHIVE_BUILD` / `__LIBARCHIVE_TEST`
- expose the unsupported-filetype helper to format writer translation units
- allow those writers to call a common error path instead of open-coding per-format diagnostics

## Dependencies

- `archive.h`
- `archive_entry.h`
- build-time macros `__LIBARCHIVE_BUILD` and `__LIBARCHIVE_TEST`

## Integration Points

This header sits at the boundary between core write infrastructure and individual format implementations. Files in this subset include it when they need the shared rejection helper but do not otherwise need broad cross-format declarations.

## Risks

- Because the header is intentionally tiny, any expansion of shared writer-private APIs will either increase coupling here or cause writers to keep using ad hoc private declarations elsewhere.
- The internal-use guard makes build configuration correctness important; if private build macros are wrong, compilation fails early.

## Test/Build Signals

- Compile-time guard `#error` is the main build signal: external inclusion should fail immediately.
- Successful compilation of the format writer sources that include this header is the practical validation that the prototype matches the implementation elsewhere in libarchive.
