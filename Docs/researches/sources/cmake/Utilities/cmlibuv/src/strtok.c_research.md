# Research: sources/cmake/Utilities/cmlibuv/src/strtok.c

## Purpose
This file implements `uv__strtok()`, a minimal re-entrant tokenizer used by libuv internals where the standard `strtok()` API would be undesirable or unavailable.

## Important APIs/Data Structures
- `char* uv__strtok(char* str, const char* sep, char** itr)` is the sole API.
- The `itr` out-parameter stores continuation state between calls, similar to `strtok_r()` style usage.

## Control Flow
- If `str` is non-NULL, tokenization starts from that string; otherwise it resumes from `*itr`.
- The implementation scans forward until it finds any separator byte, overwrites that separator with `'\0'`, updates `*itr` to the next byte, and returns the token start.
- If no separator is found before the end of the string, it sets `*itr = NULL` and returns the remaining tail as the final token.
- Unlike POSIX `strtok()`, it does not skip leading separators or collapse repeated separators; empty leading/trailing segments are therefore observable only through the caller’s initial layout assumptions.

## Dependencies
- `<stdlib.h>` and `strtok.h`.

## Integration Points
- `core.c` uses it in `uv__search_path()` to iterate over `PATH` entries without depending on libc-specific tokenizer variants.

## Risks
- Behavior differs from standard `strtok()` in subtle ways, especially around empty tokens and leading separators.
- It mutates the input buffer in place, so callers must duplicate immutable strings first, as `uv__search_path()` does.

## Test/Build Signals
- The implementation is platform-neutral and intentionally tiny.
- Its most important build signal is indirect: path-search logic depends on the tokenizer’s non-standard but stable semantics.
