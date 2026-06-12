# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_format_warc.c

## Purpose

This file implements archive writing for WARC 1.0 (`ARCHIVE_FORMAT_WARC`). It maps libarchive entries into WARC records, emits a one-time `warcinfo` record by default, then serializes each supported regular file as a `resource` record with WARC metadata headers and a CRLF-terminated body.

## Important APIs/Data Structures

- `struct warc_s`: format state holding the `omit_warcinfo` option, archive-start timestamp `now`, current entry type `typ`, a pseudo-random seed `rng`, and remaining/announced content size `populz`.
- `warc_essential_hdr_t`: compact representation of the fields needed to synthesize a WARC header block.
- `warc_uuid_t`: storage used by `_gen_uuid()` to produce random UUIDv4-style record IDs.
- `archive_write_set_format_warc()`: installs the writer and initializes time and RNG state.
- `_warc_options()`: recognizes `omit-warcinfo`.
- `_warc_header()`: emits the archive-level `warcinfo` record once, validates the entry pathname, and formats a `resource` record header for regular files.
- `_warc_data()` / `_warc_finish_entry()`: stream the body and then append the WARC end-of-record marker `\r\n\r\n`.
- `_popul_ehdr()`: synthesizes the textual WARC header fields.

## Control Flow

1. `archive_write_set_format_warc()` validates archive state, clears any previous format, allocates `struct warc_s`, captures `time(NULL)`, and registers callbacks.
2. Option processing may set `omit_warcinfo`, suppressing the initial archive metadata record.
3. On the first header, `_warc_header()` may emit a synthetic `warcinfo` record built from the static `warcinfo` payload and current timestamp.
4. The same header path then validates that the entry has a pathname and supports only regular files; unsupported file types are rejected through `__archive_write_entry_filetype_unsupported()`.
5. For a regular file, `_popul_ehdr()` constructs the WARC `resource` headers, including URI normalization, timestamps, optional UUID generation, and `Content-Length`.
6. `_warc_data()` writes at most the announced byte count.
7. `_warc_finish_entry()` appends the WARC record terminator and clears the active type marker.
8. `_warc_close()` is a no-op; `_warc_free()` frees the state.

## Dependencies

- libarchive core: `archive.h`, `archive_entry.h`, `archive_private.h`, `archive_write_private.h`
- internal helper contract: `archive_write_set_format_private.h`
- locale/random support headers: `archive_entry_locale.h`, `archive_random_private.h`
- libc time, string, stdio, and allocation facilities

## Integration Points

- Uses `__archive_write_output()` to emit both synthesized WARC headers and raw payload bytes.
- Uses `archive_entry_pathname()`, `archive_entry_mtime()`, `archive_entry_size()`, and `archive_entry_filetype()` as the only entry metadata projected into WARC.
- The internal unsupported-filetype helper aligns WARC behavior with the other format writers in this subset.
- `archive_format_name` is set to `WARC/1.0`, so frontends can report the chosen container accurately.

## Risks

- Support is narrow: only regular files become `resource` records. Other WARC record types listed in the enum are not implemented.
- `_warc_data()` clamps writes to `populz`, but the state is not decremented after writing, so overmultiple data callbacks could still attempt repeated writes up to the original announced size.
- Header size is bounded by `MAX_HDR_SIZE`; very long URIs or generated header content can cause `_popul_ehdr()` to fail and downgrade the entry.
- Generated UUIDs and timestamps are write-time derived, so byte-for-byte reproducibility is not guaranteed.

## Test/Build Signals

- Option-path signal: `omit-warcinfo` should suppress the initial `warcinfo` record.
- Content signal: each accepted regular file should produce WARC headers, exact data bytes, and a trailing `\r\n\r\n`.
- Validation signal: missing pathname returns warning/failure, and non-regular file types should be rejected consistently.
- Build signal: cross-platform timestamp formatting depends on `gmtime_r` / `gmtime_s` availability branches.
