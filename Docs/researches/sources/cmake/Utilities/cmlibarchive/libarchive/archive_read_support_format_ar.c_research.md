# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_format_ar.c

## Purpose
This file provides libarchive read support for Unix `ar` archives, including GNU/SVR4 and BSD naming conventions, symbol-table entries, GNU string tables, and BSD extended filenames embedded at the start of member payloads.

## Important APIs and data structures
- `archive_read_support_format_ar(...)`: allocates `struct ar` state and registers the format callbacks.
- `archive_read_format_ar_bid(...)`: bids on the global `!<arch>\n` signature.
- `archive_read_format_ar_read_header(...)`: consumes the archive global header once, then parses each 60-byte member header.
- `archive_read_format_ar_read_data(...)` and `archive_read_format_ar_skip(...)`: stream or skip member payload and required even-byte padding.
- `archive_read_format_ar_cleanup(...)`: frees the GNU filename table and state.

Key file-local state:
- `struct ar`
  - `entry_bytes_remaining`, `entry_bytes_unconsumed`, `entry_offset`, `entry_padding`: track payload streaming and alignment.
  - `strtab`, `strtab_size`: GNU `//` filename table storage.
  - `read_global_header`: ensures the leading archive signature is consumed exactly once.

Important helpers:
- `_ar_read_header(...)`: variant-specific member-name resolution and entry classification.
- `ar_parse_common_header(...)`: parses timestamp, uid, gid, mode, size, and resets streaming counters.
- `ar_parse_gnu_filename_table(...)`: rewrites `//` table entries in place by converting `/\n` delimiters to NUL terminators.
- `ar_atol8`, `ar_atol10`: bounded, overflow-aware parsers for fixed-width octal/decimal fields.

## Control flow
1. Registration installs bid/header/data/skip/cleanup callbacks.
2. Bid reads 8 bytes and returns `64` only for the exact `!<arch>\n` signature.
3. First header read consumes the archive global header, sets a provisional `ARCHIVE_FORMAT_AR`, and reads the first 60-byte member header.
4. `_ar_read_header`:
   - verifies the `` `\n `` member terminator,
   - heuristically distinguishes BSD vs GNU naming,
   - strips space padding and GNU trailing slash conventions,
   - handles special members:
     - `//`: GNU string table, read fully into memory and parsed,
     - `/<digits>`: GNU long-name indirection through `strtab`,
     - `#1/<len>`: BSD long name prefixed to payload,
     - `/`, `/SYM64/`, `__.SYMDEF`: symbol-table members.
5. For normal members, `ar_parse_common_header` initializes archive entry metadata and byte counters.
6. Data reads are zero-copy through `__archive_read_ahead`; after payload exhaustion the reader consumes the required one-byte pad if present.
7. Skip fast-forwards payload plus padding and clears counters.

## Dependencies
- Internal headers: `archive.h`, `archive_entry.h`, `archive_private.h`, `archive_read_private.h`.
- Relies on libarchive core read primitives: `__archive_read_register_format`, `__archive_read_ahead`, `__archive_read_consume`.
- Uses `archive_entry_*` setters to expose parsed metadata.

## Integration points
- The file plugs into libarchive's standard bidder/callback model.
- Output format metadata is updated dynamically: `"ar"`, `"ar (GNU/SVR4)"`, or `"ar (BSD)"`.
- GNU string-table state persists across later members, so parsing of one special member changes interpretation of subsequent members.
- Symbol-table entries are preserved as regular-file archive entries rather than being hidden internally.

## Risks
- Variant detection is heuristic. A 16-byte filename with no slash can be ambiguous between BSD and GNU behavior, which the comments acknowledge.
- GNU long-name lookup fails hard if the string table is missing or malformed.
- The bid function checks only the global signature, so malformed member headers are rejected later, not during bidding.
- Filename-table memory is capped, but a large valid table still allocates heap memory up to the file-local limits.
- Padding consumption after payload EOF is strict; truncated padding turns into `ARCHIVE_FATAL`.

## Test/build signals
- No optional codec/library gates appear in this file; support is always compiled when the source is present.
- Good coverage should include:
  - plain `ar`,
  - GNU long names via `//` and `/<offset>`,
  - BSD `#1/<len>` members,
  - symbol-table members,
  - odd-sized members requiring padding.
- Error-path signals are explicit: malformed string tables, oversized embedded names, truncated payload, and bad member magic each produce fatal errors.
