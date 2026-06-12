# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_format_ar.c

## Purpose
This file implements writing Unix `ar` archives in both BSD and GNU/SVR4 variants, including member header encoding, long-name handling, string-table support, and odd-byte padding.

## Important APIs/Data Structures
- `struct ar_w`: per-archive state with remaining-entry byte count, pending padding, string-table bookkeeping, and global-header emission tracking.
- Public setters: `archive_write_set_format_ar_bsd`, `archive_write_set_format_ar_svr4`.
- Main callbacks: `archive_write_ar_header`, `archive_write_ar_data`, `archive_write_ar_finish_entry`, `archive_write_ar_close`, `archive_write_ar_free`.
- Helpers: `ar_basename`, `format_octal`, `format_decimal`.

## Control Flow
- The public setters validate archive state, call the shared initializer, and then stamp the specific archive-format code/name.
- `archive_write_set_format_ar` replaces any prior format, allocates `struct ar_w`, and installs the callback table.
- `archive_write_ar_header` emits the global `!<arch>\n` header on first use, validates the pathname, distinguishes pseudo-members (`/`, `/SYM64/`, `__.SYMDEF`, `//`) from regular members, and encodes either GNU long-name references or BSD `#1/<len>` extended names.
- `archive_write_ar_data` enforces remaining-size bounds and captures GNU string-table contents for later long-name lookups.
- `archive_write_ar_finish_entry` verifies that declared data was fully consumed and appends a newline pad for odd-sized members.
- `archive_write_ar_close` emits a standalone global header when the archive is otherwise empty.

## Dependencies
- Libarchive writer internals: `archive_write_private.h`, `__archive_write_output`, `archive_entry_*`, `archive_set_error`.
- Standard memory/string helpers for long-name search and header field formatting.

## Integration Points
- The generic by-code and by-name dispatchers route `ar`, `arbsd`, `argnu`, and related requests here.
- GNU long-name support depends on a prior `//` string-table member existing in the stream before later members reference offsets into it.

## Risks
- GNU long-name support is stateful; missing or malformed string tables degrade later members to warnings/failures.
- Numeric field widths are fixed and overflow-prone, so large times, IDs, modes, or sizes are clipped to warning/error paths.
- Non-regular members are rejected except for the pseudo-member names, which means callers must not expect general filesystem object support.

## Test/Build Signals
- Variant behavior differs materially between BSD and GNU/SVR4 name encoding.
- Useful tests include long filenames, filenames with spaces, malformed/missing string tables, empty archives, odd-byte member padding, and pseudo-members used by linkers.
