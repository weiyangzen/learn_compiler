# Research: sources/gcc/gcc/m2/gm2-gcc/m2linemap.cc

## Purpose
`m2linemap.cc` wraps GCC line-map and diagnostic facilities for gm2. It tracks file and line transitions, constructs `location_t` values for columns and ranges, exposes file/line/column lookup, and provides gm2-specific error, warning, note, and internal-error helpers.

## Important APIs/data structures
- Source-location APIs:
  - `m2linemap_StartFile`, `m2linemap_EndFile`, `m2linemap_StartLine`
  - `m2linemap_GetLocationColumn`, `m2linemap_GetLocationRange`, `m2linemap_GetLocationBinary`
  - `m2linemap_UnknownLocation`, `m2linemap_BuiltinsLocation`
  - `m2linemap_GetLineNoFromLocation`, `m2linemap_GetColumnNoFromLocation`, `m2linemap_GetFilenameFromLocation`
- Diagnostic APIs:
  - `m2linemap_ErrorAt`, `m2linemap_ErrorAtf`, `m2linemap_WarningAtf`, `m2linemap_NoteAtf`
  - `m2linemap_internal_error`, `m2linemap_internal_error_at`
- Internal state and helpers:
  - `inFile` tracks whether a source file is currently active in the line table.
  - `expand_format` and `expand_message` implement Rust-inspired `%m`, `%<`, `%>`, and `%q` formatting expansion.

## Control flow
- File tracking is stateful: `StartFile` closes any currently open file before pushing a new `LC_ENTER` line-map entry; `EndFile` emits `LC_LEAVE`.
- `GetLocationBinary` only synthesizes a range location when caret/start/finish are all source locations and a filename is available; otherwise it falls back to the caret location.
- Diagnostic formatting has two layers:
  1. `*_Atf_1` wraps GCC `diagnostic_info` and `rich_location`.
  2. Public `*_Atf` entry points currently pass `"%s"` and the provided message string, treating the caller input as literal text rather than as a printf-style format.
- `m2linemap_internal_error_at` expands gm2-specific format markers and then routes to `internal_error` with a synthesized `file:line:column` prefix when possible.

## Dependencies
- GCC line-map and diagnostics infrastructure from `gcc-consolidation.h`.
- gm2 helpers:
  - `m2options` for `GetCpp`, which suppresses source lookup when running in cpp-oriented mode.
  - `m2color` for quoted diagnostic formatting.
  - `m2assert`, `m2block`, `m2decl`, `m2expr`, `m2tree`, `m2type`.

## Integration points
- Used wherever gm2 needs to stamp tree nodes or diagnostics with source locations.
- Bridges parser/source tracking to GCC diagnostics and internal errors.
- Option-sensitive behavior (`M2Options_GetCpp`) means diagnostics and source reporting are coordinated with preprocessing mode.

## Risks
- `GetLocationBinary` temporarily pushes a new file entry and asserts `inFile`, but `inFile` is not updated inside that helper before the assertion. Because `linemap_add` itself does not touch this module-local flag, the assertion relies on prior state and is fragile.
- The public `ErrorAtf`/`WarningAtf`/`NoteAtf` wrappers discard real varargs formatting capability and always pass the input as a literal `%s` string.
- Manual format expansion for internal errors supports only a narrow subset of GCC-style markers and can diverge from other diagnostics.

## Test/build signals
- No local tests are present.
- Build signals include direct use of GCC `line_table`, `rich_location`, and diagnostic APIs.
- Regression tests should cover nested file enter/leave behavior, binary expression location synthesis, and `%m`/quoted-format expansion in internal errors.
