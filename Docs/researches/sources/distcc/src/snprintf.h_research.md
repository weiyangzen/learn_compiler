# Research: sources/distcc/src/snprintf.h

## Purpose
Declares fallback printf-family functions and the distcc-specific `checked_asprintf()` wrapper while adding GCC format-checking attributes when available.

## Important APIs/data structures
- `PRINTF_ATTRIBUTE(a1, a2)` annotates format-string APIs on GCC builds.
- Conditionally declares `vasprintf`, `snprintf`, `asprintf`, and `vsnprintf` only when configure determined libc lacks them.
- Always declares `checked_asprintf()`.

## Control flow
There is no runtime logic. The header’s main job is compile-time adaptation: expose compatibility function prototypes only when needed so the corresponding definitions in `snprintf.c` can satisfy callers.

## Dependencies
Requires `config.h` feature-test macros and `<stdarg.h>` for `va_list`.

## Integration points
Included by most files that build paths, log messages, or protocol strings. It centralizes the project’s printf portability story.

## Risks
Mismatches between configure results and actual libc declarations would create duplicate prototype or signature issues. Because this header is widely included, mistakes here ripple through the entire build.

## Test/build signals
Compiler format warnings and clean linking against either libc or `snprintf.c` are the primary signals. `checked_asprintf()` usage across the tree is a practical integration check.
