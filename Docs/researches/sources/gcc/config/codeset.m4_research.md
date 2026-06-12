# Research: sources/gcc/config/codeset.m4

## Purpose
`codeset.m4` checks whether the system provides `nl_langinfo(CODESET)` so software can query the locale character set at runtime.

## Important APIs/data structures
It defines one macro, `AM_LANGINFO_CODESET`, caches the result in `am_cv_langinfo_codeset`, and may define `HAVE_LANGINFO_CODESET`.

## Control flow
The macro performs an `AC_TRY_LINK` against `<langinfo.h>` and a simple `nl_langinfo(CODESET)` call. Successful linkage defines `HAVE_LANGINFO_CODESET`.

## Dependencies
It depends on the C library, `<langinfo.h>`, and Autoconf link tests.

## Integration points
Generated configuration headers use the result so runtime code can conditionally call `nl_langinfo(CODESET)`.

## Risks
This is a link-time availability test only; it does not validate locale correctness or any specific codeset behavior.

## Test/build signals
Signals are the configure cache result and `HAVE_LANGINFO_CODESET` in generated headers.
