# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_format_gnutar.c

## Purpose
This file registers and implements libarchive's GNU tar writer backend. It converts `archive_entry` metadata and streamed file payloads into GNU tar headers plus data blocks, including GNU long name (`L`) and long link (`K`) extension records when pathname or linkname exceed classic tar field limits.

## Important APIs/data structures
- `archive_write_set_format_gnutar(struct archive *)`: allocates `struct gnutar`, installs writer callbacks on `struct archive_write`, and marks the archive format as `ARCHIVE_FORMAT_TAR_GNUTAR`.
- `struct gnutar`: per-writer state holding pending data counts (`entry_bytes_remaining`, `entry_padding`), converted metadata strings (`pathname`, `linkname`, `uname`, `gname`), and charset conversion handles.
- `archive_write_gnutar_options(...)`: currently handles `hdrcharset`, resolving a target output charset through `archive_string_conversion_to_charset`.
- `archive_write_gnutar_header(...)`: normalizes an input `archive_entry`, performs string conversion, emits GNU longname/longlink pseudo-entries if needed, formats the real 512-byte tar header, and initializes payload accounting.
- `archive_format_gnutar_header(...)`: fills a header block from `template_header`, copies string fields, formats numeric fields, sets the typeflag, and computes checksum.
- `archive_write_gnutar_data(...)`, `archive_write_gnutar_finish_entry(...)`, `archive_write_gnutar_close(...)`: stream file data, pad each entry to 512-byte boundaries, and append the two zero blocks required at end-of-archive.
- Numeric helpers `format_number`, `format_256`, `format_octal`: encode uid/gid/size/dev numbers as octal when possible and GNU base-256 otherwise.

## Control flow
1. `archive_write_set_format_gnutar` installs the callback table and allocates format state.
2. Option parsing may set `hdrcharset`; otherwise header strings use the archive's default write conversion.
3. `archive_write_gnutar_header` validates pathname presence, zeroes data size for non-regular or linked entries, and forces directory names to end with `/`.
4. On Windows it normalizes path separators through `__la_win_entry_in_posix_pathseparator`.
5. It converts pathname, uname, gname, hardlink, and symlink text through `archive_entry_*_l` helpers, degrading to warnings when malformed multibyte strings can still be reused.
6. If linkname or pathname exceed 100 bytes, it emits synthetic `././@LongLink` or `././@LongName` records with typeflags `K` or `L`, writes the long string plus trailing NUL, then pads to a 512-byte boundary.
7. It maps libarchive file types to GNU tar typeflags, rejects sockets/unknowns via `__archive_write_entry_filetype_unsupported`, formats the real header, writes it, and records remaining payload bytes plus trailing padding.
8. `archive_write_gnutar_data` clamps writes to `entry_bytes_remaining`, forwards bytes to `__archive_write_output`, and decrements the remaining count.
9. `archive_write_gnutar_finish_entry` emits NUL bytes for any unwritten remainder plus alignment padding, then resets entry counters.
10. `archive_write_gnutar_close` writes the final 1024 bytes of zero blocks; `archive_write_gnutar_free` releases `struct gnutar`.

## Dependencies
- Internal libarchive writer interfaces from `archive_write_private.h` and `archive_write_set_format_private.h`.
- Entry metadata and locale/string-conversion helpers from `archive_entry.h` and `archive_entry_locale.h`.
- Internal output helpers such as `__archive_write_output`, `__archive_write_nulls`, `archive_set_error`, and `__archive_write_entry_filetype_unsupported`.
- Windows-only path normalization helper `__la_win_entry_in_posix_pathseparator`.

## Integration points
- This backend is selected by higher-level libarchive code through `archive_write_set_format_gnutar`.
- It consumes caller-provided `archive_entry` objects and mutates some visible fields, notably forcing directory pathnames to end in `/` and zeroing data size for entries that cannot carry payloads in tar.
- Charset configuration integrates with archive-wide string conversion policy; `hdrcharset` overrides the default conversion path.
- Data-path integration is callback-based: libarchive core drives `format_write_header`, `format_write_data`, `format_finish_entry`, `format_close`, and `format_free`.

## Risks
- `uname` and `gname` longer than 32 bytes are silently truncated; the file even calls this out with TODO comments, so interoperability depends on reader tolerance.
- `mtime` is written with octal formatting only, with a comment asserting practical safety before 2106; very large timestamps are not handled with the same fallback path as uid/gid/size.
- Base-256 formatting assumes the field width is sufficient and does not reject negative values distinctly; `format_octal` clamps negatives to zero, which can hide problematic metadata.
- Directory pathname rewriting is in-place from the caller's perspective, which may surprise upstream code that reuses the same `archive_entry`.
- Windows path cleanup has an explicit warning about CP932-style multibyte backslash ambiguity when using narrow strings.
- Long pathname/linkname support relies on GNU-specific pseudo-entries, so strict non-GNU tar consumers may not reconstruct names.

## Test/build signals
- This unit is highly portable but contains platform-specific branches for `_WIN32` and `__CYGWIN__`.
- It uses defensive error propagation with `ARCHIVE_OK`, `ARCHIVE_WARN`, `ARCHIVE_FAILED`, and `ARCHIVE_FATAL`, which suggests callers are expected to distinguish soft charset warnings from hard formatting failures.
- The code is self-contained and has no local test scaffolding; useful build signals are successful compilation against libarchive internals and runtime exercise of long-name, charset-conversion, device-node, and non-regular-entry cases.
- TODO comments around long `uname`/`gname` handling indicate an area where behavioral tests would be valuable because the implementation currently truncates rather than extending metadata.
