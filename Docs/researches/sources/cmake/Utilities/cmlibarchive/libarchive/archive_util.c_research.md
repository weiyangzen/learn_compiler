# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_util.c

## Purpose
This file collects core utility services shared across libarchive: version/error accessors, archive state cleanup, temporary-file creation, close-on-exec enforcement, and a legacy string-sorting helper. It is a foundational support layer rather than a format-specific implementation.

## Important APIs/Data Structures
- Archive metadata/error helpers: `archive_version_number`, `archive_version_string`, `archive_errno`, `archive_error_string`, `archive_file_count`, `archive_format`, `archive_format_name`, `archive_compression`, `archive_compression_name`, `archive_position_compressed`, `archive_position_uncompressed`, `archive_clear_error`, `archive_set_error`, `archive_copy_error`.
- Cleanup/fatal helpers: `__archive_clean`, `__archive_errx`.
- Temp-file APIs: `__archive_mktemp`, `__archive_mkstemp`, platform-specific internal `__archive_mktempx`, and `__archive_get_tempdir`.
- Descriptor helper: `__archive_ensure_cloexec_flag`.
- Legacy sort helper: `archive_utility_string_sort`.
- Works primarily on `struct archive` and `struct archive_string`.

## Control Flow
The file splits into several utility families. Error accessors are straightforward getters/setters, with `archive_set_error` delegating formatting to `archive_string_vsprintf`. `__archive_errx` writes a fatal prefix and message to stderr then exits immediately. Temporary-file creation branches heavily by platform: Windows builds generate secure random names with BCrypt or CryptoAPI, verify/create under a directory, and open via Win32 APIs; POSIX builds prefer `mkstemp`, optionally `O_TMPFILE`, and otherwise fall back to an internal random-name loop that uses `archive_random`. `__archive_ensure_cloexec_flag` conditionally sets `FD_CLOEXEC` after descriptor creation. The old string sort helper counts null-terminated entries then calls `qsort`.

## Dependencies
- Includes platform headers for file creation, randomness, and optional compression libraries.
- Uses `archive_random_private.h`, `archive_string.h`, and `archive_private.h`.
- Depends on functions exposed by `archive_virtual.c` (`archive_filter_code`, `archive_filter_name`, `archive_filter_bytes`) for compression/position queries.
- Windows temp-file paths depend on helpers from `archive_windows.c`, especially `__la_win_permissive_name_w` and `la_dosmaperr`.

## Integration Points
- Every archive object uses `archive_set_error`/`archive_clear_error`; this is central error infrastructure for libarchive.
- Writer/reader lifecycles call `__archive_clean` during teardown.
- Format/filter code can request temp files through `__archive_mktemp` rather than open-coding platform logic.
- The file bridges low-level randomness and platform I/O layers to higher-level archive subsystems.

## Risks
- `__archive_errx` terminates the process, so callers must reserve it for internal invariant failures.
- Temp-file creation has extensive platform branching and security-sensitive behavior; regressions here can create races, permission issues, or leaked temp files.
- `archive_version_details.c` and other callers rely on string/error helpers, so accidental formatting or lifetime changes can ripple widely.
- There appears to be a likely typo-level integration hazard elsewhere because callers may assume all library/version accessors here have matching semantics.

## Test/Build Signals
- Rich platform conditionals make this file highly dependent on multi-OS build coverage.
- Temp-file logic has explicit security commentary and cloexec handling, signaling that regression tests should cover secure creation and descriptor inheritance.
- Legacy compatibility blocks guarded by `ARCHIVE_VERSION_NUMBER < 4000000` show that some APIs are transitional and should be covered only as long as compatibility remains required.
