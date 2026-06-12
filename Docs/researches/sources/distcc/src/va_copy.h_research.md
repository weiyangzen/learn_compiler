# Research: sources/distcc/src/va_copy.h

## Purpose
Normalizes `va_list` copying across pre-C99 and C99-era compilers so logging and formatting code can safely reuse variadic argument lists.

## Important APIs/data structures
- `VA_COPY(dest, src)` abstracts `va_copy`, `__va_copy`, or plain assignment.
- `VA_COPY_END(dest)` either calls `va_end()` when required or becomes a no-op.

## Control flow
This is entirely preprocessor-driven portability logic. It selects the strongest available `va_list` copy primitive based on configure macros.

## Dependencies
Requires `<stdarg.h>` and correct `HAVE_VA_COPY`/`HAVE_UNDERSCORE_UNDERSCORE_VA_COPY` detection.

## Integration points
Used by `trace.c` and `snprintf.c`, both of which need to fan out or preserve `va_list` state across multiple formatting passes.

## Risks
The final fallback assumes raw `va_list` assignment is safe, which is not universally true on all historic platforms. That is a known compromise in portability code like this.

## Test/build signals
Successful builds on older compilers and correct multi-sink logging without garbled variadic output are the practical signals.
