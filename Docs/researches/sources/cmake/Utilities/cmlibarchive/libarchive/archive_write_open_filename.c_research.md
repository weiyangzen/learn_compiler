# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_open_filename.c

## Purpose
This file opens an output archive by pathname, handling multibyte and wide-character filenames and then delegating actual streaming to file-descriptor writes.

## Important APIs/Data Structures
- `struct write_file_data`: stores the opened descriptor plus an `archive_mstring` filename in both MBS/WCS-capable form.
- Public entry points: `archive_write_open_file`, `archive_write_open_filename`, `archive_write_open_filename_w`.
- Internal helpers: `open_filename`, `file_open`, `file_write`, `file_close`, `file_free`.

## Control Flow
- `archive_write_open_file` is a compatibility wrapper over `archive_write_open_filename`.
- `archive_write_open_filename` and `_w` special-case null/empty names to stdout via `archive_write_open_fd`; otherwise they normalize the name into `archive_mstring` storage and call `archive_write_open2`.
- `file_open` converts the stored name to the platform-native representation, opens/truncates the file, applies close-on-exec where needed, performs `fstat`, sets default last-block policy, and installs skip-file protection for regular files.
- `file_write` loops on `write` with `EINTR` retry.
- `file_close` closes the descriptor; `file_free` releases the name buffers.

## Dependencies
- POSIX I/O and metadata: `open`, `close`, `write`, `fstat`, `O_*` flags.
- Windows-specific path handling: `_wopen`, `__la_win_permissive_name_w`.
- Libarchive string infrastructure: `archive_mstring_copy_*`, `archive_mstring_get_*`, `archive_mstring_clean`.

## Integration Points
- This is the pathname-oriented transport adapter layered under generic `archive_write` format/filter code.
- It composes with `archive_write_open_fd` behavior conceptually, but inlines its own open/stat/skip logic because it owns the descriptor lifecycle.

## Risks
- Filename conversion failures are fatal and platform-dependent, especially across MBS/WCS boundaries.
- The open path always truncates the destination, so callers rely on higher layers for overwrite policy.
- Windows permissive-name handling means path normalization must stay aligned with the rest of libarchive’s Windows path strategy.

## Test/Build Signals
- Compile-time divergence exists between native Windows and POSIX-style builds.
- Good coverage should include empty filename to stdout, wide-path opens on Windows, close-on-exec behavior, conversion failures, and skip-file detection on regular outputs.
