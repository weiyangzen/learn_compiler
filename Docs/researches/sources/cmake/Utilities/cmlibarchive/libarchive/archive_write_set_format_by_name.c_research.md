# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_format_by_name.c

## Purpose
This file provides string-based format selection for archive writers, mapping human-readable names and aliases onto concrete format installers.

## Important APIs/Data Structures
- Static `names[]` table: maps names like `7zip`, `cpio`, `newc`, `ustar`, `zip`, `arbsd`, and many aliases to setter functions.
- `archive_write_set_format_by_name(struct archive *a, const char *name)`: public dispatcher.

## Control Flow
- The function performs a linear `strcmp` search across the alias table.
- On match, it invokes the corresponding `archive_write_set_format_*` routine.
- On miss, it records `EINVAL`, marks the archive state as fatal, and returns `ARCHIVE_FATAL`.

## Dependencies
- Standard `strcmp`.
- Libarchive format setter declarations and core archive state/error fields.

## Integration Points
- This is the name-based counterpart to `archive_write_set_format`.
- Alias coverage determines what CLI or API layers can accept as user-facing format strings without adding their own translation layer.

## Risks
- Alias maintenance is manual; drift from the numeric dispatcher or from documentation can create inconsistent user-visible behavior.
- Name matching is case-sensitive, unlike some option parsers, so callers must normalize input themselves if they want looser behavior.

## Test/Build Signals
- Tests should cover canonical names, alias names, and the fatal-state transition on unknown names.
- Adding a new format should generally require updating this table alongside the numeric dispatch table.
