# Research: sources/autoconf/lib/autoconf/libs.m4

## Purpose
This file provides library-detection macros. It covers generic “find a symbol in some library” probes, direct `-lfoo` checks, and the larger X11 discovery stack that computes include paths, library paths, and ancillary X libraries needed for successful builds.

## Important APIs/data structures
- `AC_SEARCH_LIBS(FUNCTION, SEARCH-LIBS, ...)` iterates over candidate libraries, trying the bare link first and then each `-l` option until the symbol resolves.
- `AC_CHECK_LIB(LIBRARY, FUNCTION, ...)` tests a specific library for a specific symbol, caching into `ac_cv_lib_*_*` and optionally defining `HAVE_LIB*`.
- `AH_CHECK_LIB` prepares autoheader templates for library defines.
- `AC_HAVE_LIBRARY` is the obsolete compatibility wrapper that normalizes legacy library-name spellings and forwards to `AC_CHECK_LIB`.
- `_AC_PATH_X_XMKMF`, `_AC_PATH_X_DIRECT`, `_AC_PATH_X`, `AC_PATH_X`, and `AC_PATH_XTRA` implement the X11 search flow and compute `x_includes`, `x_libraries`, `X_CFLAGS`, `X_LIBS`, `X_PRE_LIBS`, and `X_EXTRA_LIBS`.

## Control flow
Generic callers use `AC_SEARCH_LIBS` when they care about a symbol but not the exact library. The macro first links without extra libraries, then saves and rewrites `LIBS` repeatedly while trying each candidate library, caching the winning result or `no`. `AC_CHECK_LIB` is narrower: it tests one `-l` option, caches the boolean outcome, defines a `HAVE_LIB*` symbol on success, and restores `LIBS` after the probe.

The X path is more involved. `_AC_PATH_X` requires a C compiler, attempts a straightforward X link first, and if that fails on a native build it falls back to `xmkmf`-based inference and direct filesystem searches for headers and libraries. `AC_PATH_X` then turns the cache result into public shell variables and error messages around invalid user-specified directories.

`AC_PATH_XTRA` builds on `AC_PATH_X`. If X is present, it probes linker syntax such as `-R`, checks for supporting libraries like `dnet`, `nsl`, `socket`, `posix`, `ipc`, and `ICE`, and finally exports the computed X build variables with `AC_SUBST`.

## Dependencies
- Core Autoconf probe machinery including `AC_CACHE_CHECK`, `AC_LINK_IFELSE`, `AC_LANG_CALL`, `AC_LANG_PROGRAM`, `AS_VAR_*`, and `AC_SUBST`.
- `AC_PROG_CC` via `_AC_PATH_X`, because X probing is performed in C and needs finalized cross-compiling state.
- External dependencies on the system linker, X11 headers/libraries, `xmkmf`, and filesystem layout conventions.

## Integration points
- Used by packages that need optional or required third-party libraries without hard-coding link flags.
- Feeds `LIBS`, `x_includes`, `x_libraries`, `X_CFLAGS`, `X_LIBS`, `X_PRE_LIBS`, and `X_EXTRA_LIBS` into later configure logic and generated makefiles.
- Autoheader integration via `AH_CHECK_LIB` exposes library-detection results to generated headers.

## Risks
- Library checks are order-sensitive because they manipulate `LIBS`; callers with unusual linker requirements can still get false negatives.
- `AC_CHECK_LIB` intentionally conflates “library plus symbol” with a broad `HAVE_LIB*` define, which the file itself labels as suspicious because the define does not encode the tested symbol.
- X detection contains a large amount of historical platform logic. It is easy for changes in linkers, filesystem layout, or cross-compiling behavior to invalidate one of its branches.

## Test/build signals
- Positive generic signals are populated `ac_cv_search_*` or `ac_cv_lib_*_*` cache entries and successful trial links.
- X success is reflected in `have_x`, `x_includes`, `x_libraries`, and substituted `X_*` variables.
- Failure signals include unresolved link probes, explicit `AC_MSG_ERROR` for malformed X directory arguments, and `X_DISPLAY_MISSING` when the X stack is unavailable.
