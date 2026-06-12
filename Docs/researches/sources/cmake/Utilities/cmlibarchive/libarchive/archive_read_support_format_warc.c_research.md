# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_format_warc.c

## Purpose
This file implements a minimal WARC reader for libarchive. It recognizes WARC records, parses enough record metadata to expose selected records as regular `archive_entry` objects, and skips unsupported record types. The implementation is intentionally narrow: it mainly exports `resource` and `response` records whose target URIs can be turned into plausible file paths.

## Important APIs/data structures
- `archive_read_support_format_warc()` allocates `struct warc_s` and registers the format using `_warc_bid`, `_warc_rdhdr`, `_warc_read`, `_warc_skip`, and `_warc_cleanup`.
- `struct warc_s` stores content-length tracking (`cntlen`, `cntoff`, `unconsumed`), a reusable pathname string pool, the previously seen version number, and a formatted version string buffer.
- `warc_type_t` classifies record types, but the parser only recognizes `WT_RSRC` and `WT_RSP` as exportable. All other enum values are effectively skip-only.
- Header parsers are small targeted helpers: `_warc_rdver()` parses the first-line version marker, `_warc_rdtyp()` reads `WARC-Type`, `_warc_rduri()` extracts a usable suffix from `WARC-Target-URI`, `_warc_rdlen()` parses `Content-Length`, and `_warc_rdrtm()` / `_warc_rdmtm()` parse ISO-like timestamps.
- `xmemmem()` is the local substring-search utility used by the header scanners; `_warc_find_eoh()` and `_warc_find_eol()` are built on top of it.
- `xstrpisotime()`, `strtoi_lim()`, and `time_from_tm()` provide strict UTC timestamp parsing without relying on `strptime()`.

## Control flow
- `_warc_bid()` peeks at the first 12 bytes, requires a `WARC/<major>.<minor>` signature, and only bids for versions in the range 0.12 through 1.0.
- `_warc_rdhdr()` is the main header parser. It probes ahead, finds the header terminator `\r\n\r\n`, validates version support, requires `Content-Length`, and requires a valid `WARC-Date`.
- After common validation, `_warc_rdhdr()` classifies the record via `WARC-Type`. Only `resource` and `response` continue toward entry creation; all other types are treated as non-exportable.
- For exportable records, `_warc_rduri()` extracts a pathname candidate from `WARC-Target-URI`. `file://` URIs are kept as-is after the scheme separator, while `http://` and `ftp://` URIs strip the host and keep the path portion. URIs ending in `/` are intentionally rejected to avoid synthesizing directory endpoints as files.
- The reader then tries to parse `Last-Modified`; if absent or invalid, it falls back to `WARC-Date` for `mtime`. It consumes the header bytes, fills an `archive_entry` as a regular file with mode `0644`, and sets `ctime` from record time plus `mtime` from content metadata.
- If the record type is unsupported or the URI cannot produce a usable filename, `_warc_rdhdr()` skips the record body with `_warc_skip()` and restarts scanning at the next record.
- `_warc_read()` streams up to the remaining `Content-Length`, using `cntoff` and `unconsumed` to coordinate repeated `__archive_read_ahead()` calls. `_warc_skip()` consumes the unread body plus the trailing `\r\n\r\n` record separator.

## Dependencies
- Core libarchive read hooks: `__archive_read_register_format()`, `__archive_read_ahead()`, `__archive_read_consume()`, `archive_entry_*`, and `archive_set_error()`.
- Standard C library helpers for allocation, string scanning, numeric conversion, character classification, and time conversion.
- No XML, compression, checksum, or archive-private metadata layers are involved beyond the normal `archive_read` interfaces.

## Integration points
- The reader integrates as a standard libarchive format module and surfaces accepted WARC payloads as ordinary regular-file entries.
- Record metadata is mapped into generic libarchive fields only loosely: pathname from `WARC-Target-URI`, size from `Content-Length`, `ctime` from `WARC-Date`, and `mtime` from `Last-Modified` when present.
- Unsupported WARC record classes are not exposed upward; integration with callers depends on the skip-and-rescan behavior in `_warc_rdhdr()`.

## Risks
- Format coverage is deliberately incomplete. `_warc_rdtyp()` only recognizes `resource` and `response`, even though the enum lists more WARC types.
- Header probing assumes the full header terminator appears within the current read-ahead window. The file comments acknowledge this may reject unusually large but compliant headers.
- `_warc_rduri()` only handles `file`, `http`, and `ftp` schemes and intentionally drops records whose paths end in `/`, so some valid archived resources are silently skipped.
- `_warc_skip()` assumes a fixed four-byte separator after the content body. Archives that deviate from this layout will desynchronize the stream.
- Timestamp parsing is strict and UTC-specific. Any deviation from the expected `YYYY-MM-DDTHH:MM:SSZ` layout causes failure.
- `_warc_rdlen()` uses `strtol()` and returns a `ssize_t`-like result after parsing into `long int`, so very large content lengths may be platform-sensitive.

## Test/build signals
- Build dependencies are modest: this file only relies on common C headers and libarchive's standard read interfaces.
- The implementation has explicit failure points for bad record version, bad content length, bad record time, malformed headers, and truncated content, which indicates negative-path behavior is important.
- The top-of-file TODO documents a known behavioral gap around endpoint URIs ending in `/`, which is a clear signal for missing option coverage or edge-case tests.
- Because the reader exports only two WARC record types, useful tests should distinguish supported-record extraction from unsupported-record skipping and verify repeated `start_over` scanning across mixed-record streams.
