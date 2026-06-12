# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_format_filter_by_ext.c

## Purpose
This file provides filename-suffix based auto-selection of both archive format and compression filter.

## Important APIs/Data Structures
- Static `names[]` table: maps filename suffixes to a format setter and a filter-adder, for example `.7z`, `.zip`, `.cpio`, `.tar`, `.tgz`, `.tar.gz`, `.tar.bz2`, and `.tar.xz`.
- Helpers: `cmpsuff`, `get_array_index`.
- Public entry points: `archive_write_set_format_filter_by_ext`, `archive_write_set_format_filter_by_ext_def`.

## Control Flow
- `cmpsuff` compares a candidate filename’s tail against a known suffix.
- `get_array_index` linearly searches the suffix table and returns the first match.
- `archive_write_set_format_filter_by_ext` looks up the filename, applies the format setter first, and if that succeeds applies the corresponding filter.
- `archive_write_set_format_filter_by_ext_def` retries lookup using a caller-supplied default extension when the original filename does not match anything.
- Unknown suffixes set `EINVAL`, mark the archive state fatal, and return `ARCHIVE_FATAL`.

## Dependencies
- Standard string routines: `strlen`, `strcmp`.
- Libarchive format setters and filter adders such as `archive_write_add_filter_gzip`, `archive_write_add_filter_bzip2`, and `archive_write_add_filter_xz`.
- Platform-specific choice between BSD and GNU `ar` defaulting based on host OS macros.

## Integration Points
- This file bridges a user-facing filename heuristic to two separate libarchive subsystems: format installation and filter installation.
- The ordering in `names[]` is part of behavior because the first matching suffix wins.

## Risks
- Suffix detection is purely textual and case-sensitive; it does not inspect file contents or allow multiple equivalent casing variants.
- The table is intentionally partial, so many valid archive suffixes are unsupported unless callers supply `def_ext` or configure format/filter manually.
- Platform-specific `.a`/`.ar` dispatch means the same extension can imply different ar dialects on BSD versus non-BSD hosts.

## Test/Build Signals
- Tests should cover each mapped suffix, unknown-suffix failure, `def_ext` fallback, and the guarantee that format selection happens before filter selection.
