# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_format_cpio_binary.c

## Purpose
This file implements the historical binary cpio writer variants: PWB and 7th Edition little-endian format.

## Important APIs/Data Structures
- `struct cpio`: tracks remaining bytes for the current entry, synthetic inode mapping for hardlink preservation, and optional/default header character-set conversion state.
- Packed `struct cpio_binary_header`: the exact 26-byte on-disk header.
- Public setters: `archive_write_set_format_cpio_pwb`, `archive_write_set_format_cpio_bin`.
- Main callbacks: `archive_write_binary_options`, `archive_write_binary_header`, `archive_write_binary_data`, `archive_write_binary_finish_entry`, `archive_write_binary_close`, `archive_write_binary_free`.
- Helpers: `la_swap16`, `la_swap32`, `synthesize_ino_value`, `get_sconv`, `write_header`.

## Control Flow
- `archive_write_set_format_cpio_binary` validates packed-header size, replaces any previous format, allocates state, installs callbacks, and stamps either PWB or 7th Edition format identity.
- `archive_write_binary_options` currently handles `hdrcharset` by preparing a pathname conversion object.
- `archive_write_binary_header` validates file type, pathname, and size requirements before delegating to `write_header`.
- `write_header` converts names, synthesizes 16-bit inode values for hardlinks, rejects unsupported socket/fifo types and PWB symlinks, writes the packed header and pathname, emits symlink contents inline when needed, and tracks padded entry length.
- `archive_write_binary_data` bounds writes to the remaining declared payload.
- `archive_write_binary_close` appends a `TRAILER!!!` terminator entry.
- `archive_write_binary_finish_entry` writes null padding up to the rounded remaining size.

## Dependencies
- Libarchive entry and locale APIs for path/symlink conversion.
- Internal writer helpers such as `__archive_write_output` and `__archive_write_nulls`.
- Platform-specific path-separator normalization on Windows via `__la_win_entry_in_posix_pathseparator`.

## Integration Points
- The generic format dispatchers select this implementation for `pwb` and `bin` names/codes.
- Synthetic inode mapping is necessary because hardlink semantics in cpio depend on inode identity even though the format cannot store native 64-bit inode values.

## Risks
- Header field widths are extremely small; inode exhaustion, large files, unsupported file types, or character-set conversion failures are common failure modes.
- The hardlink map uses inode only, not device/inode pairs, which the file itself notes as an accuracy limitation.
- Packed-struct assumptions are validated, but portability still depends on correct compiler packing behavior.

## Test/Build Signals
- Tests should cover both PWB and bin variants, hardlinks with repeated inode mapping, symlink rejection in PWB, large-file overflow, trailer emission, and `hdrcharset` conversion failures.
