# Research: sources/bison/src/location.c

## Purpose
This file implements Bison's source-location computation and caret-style diagnostic rendering. It tracks line, column, and byte offsets through multibyte input, formats locations compactly for diagnostics, and quotes the relevant source line with highlighting and optional fix-it suggestions.

## Important APIs/Data Structures
Public APIs are `location_compute`, `location_print`, `caret_init`, `caret_free`, `location_caret`, `location_caret_suggestion`, `location_empty`, and `boundary_set_from_string`. Important internal state includes `empty_loc`, terminal-width configuration, locale-dependent ellipsis handling, and the persistent `caret_info` cache that remembers the current quoted file, line offset, width, and multibyte stream state.

## Control Flow
`location_compute` copies the current scanner boundary into `loc->start`, advances the boundary over a token with `boundary_compute`, stores `loc->end`, and emits overflow complaints when counters saturate. `location_print` chooses either verbose trace output or a compact range format that collapses repeated file/line prefixes. The caret subsystem lazily opens a regular file, seeks to the relevant line, computes printable width and truncation, then emits the source line and a second caret/tilde underline line with style markup. `boundary_set_from_string` reverses serialized `file:line.column@byte` strings back into `boundary` values.

## Dependencies
The implementation depends on multibyte I/O and width libraries, terminal/ioctl APIs, quoting, diagnostics, and runtime option flags from `getargs.h`. It also uses `uniqstr_new` via `location.h` when decoding stored boundaries.

## Integration Points
Scanner and parser code use `location_compute` while lexing/reading the grammar. Diagnostic code uses `location_print` and the caret functions to present parse, option, or semantic errors. `muscle-tab.c` serializes and deserializes locations using the same boundary format, so this file also supports `%define` metadata storage.

## Risks
This code is sensitive to multibyte width calculations, CRLF normalization, terminal width discovery, and the possibility that source files changed after scanning. The caret cache intentionally reuses open files and offsets, which is efficient but makes lifecycle and invalidation subtle. Range printing also has many formatting branches, so regressions are likely to show up as slightly wrong user diagnostics rather than crashes.

## Test/Build Signals
`local.mk` builds `src/location.c` into the executable. Runtime signals include correct line/column advancement, stable location formatting in traces, and visually aligned caret diagnostics under multibyte input, tabs, long lines, and truncated displays.
