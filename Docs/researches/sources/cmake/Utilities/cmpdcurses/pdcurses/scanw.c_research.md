# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/scanw.c

## Purpose
Implements `scanf`-style input for curses windows by first reading a line with `wgetnstr()` and then parsing it with `vsscanf()` or an internal fallback scanner. It is the parsing counterpart to `printw.c`.

## Important APIs/Data Structures
Public APIs are `vwscanw()`, `scanw()`, `wscanw()`, `mvscanw()`, `mvwscanw()`, and the compatibility alias `vw_scanw()`. When the platform lacks `vsscanf`, the file provides `_pdc_vsscanf()` plus parsing helpers/macros operating on a temporary input buffer.

## Control Flow
`vwscanw()` reads up to 255 characters with `wgetnstr()` into `scanbuf` and then parses them with `vsscanf()`. The wrapper functions only handle `va_list` setup and optional cursor movement. In fallback builds, `_pdc_vsscanf()` manually walks the format string and input buffer, supporting whitespace skipping, literal matching, strings/character classes, integer formats, floating-point formats, `%n`, length modifiers `h/l`, assignment suppression, and bounded field widths.

## Dependencies
Depends on `wgetnstr()` from `getstr.c`, on `move()`/`wmove()`, and on either the system `vsscanf()` or the internal scanner’s use of C library classification functions. Parsing semantics therefore depend partly on build configuration.

## Integration Points
Applications expecting curses-native scanned input use this file as the bridge from terminal editing to typed values. It sits directly on top of the string input semantics from `getstr.c`, so erase/kill-line behavior influences what gets parsed.

## Risks
The internal fallback scanner is substantial custom parsing code and therefore a maintenance and correctness hotspot, especially for edge cases around widths, exponents, and character-class parsing. The 255-byte input buffer truncates long lines before parsing. Return values follow `scanf` conventions, so callers must distinguish `ERR` from partial match counts.

## Test/Build Signals
Tests should cover both build modes when possible: system `vsscanf()` and fallback `_pdc_vsscanf()`. High-value cases include integer radix handling, floats with exponents, `%[]`, assignment suppression, width limits, and input truncated at 255 characters.
