# Research: sources/gcc/include/fnmatch.h

## Purpose
This header declares GNU-style filename pattern matching via `fnmatch` and publishes the flag bits and return code needed by callers. It is a compatibility-oriented imported interface rather than a GCC-specific abstraction.

## Important APIs/data structures
The main API is `int fnmatch(const char *pattern, const char *string, int flags)`, expressed through the legacy `__P` prototype macro for ANSI/non-ANSI compatibility. Flag macros include `FNM_PATHNAME`, `FNM_NOESCAPE`, `FNM_PERIOD`, and, when GNU or sufficiently permissive feature macros are enabled, `FNM_FILE_NAME`, `FNM_LEADING_DIR`, and `FNM_CASEFOLD`. `FNM_NOMATCH` is the non-match sentinel result.

## Control flow
Runtime control flow lives in the implementation, but the header defines how callers select matching semantics. Flags toggle slash handling, escape interpretation, leading-dot behavior, optional directory-tail acceptance, and case folding. The preprocessor also undefines potentially conflicting prior definitions before reintroducing its own constants.

## Dependencies
The header depends on C/C++ language mode checks to define `__P`, and on feature-test macros such as `_POSIX_C_SOURCE` and `_GNU_SOURCE` to expose GNU-only extensions. It intentionally avoids broader includes.

## Integration points
Any code doing shell-style or pathname-style matching can include this header and remain compatible with GNU libc conventions. It is especially relevant for utilities that need identical pattern semantics across environments or that vendor a local `fnmatch` declaration.

## Risks
This is an old-compatibility header. The `__P` machinery and conditional prototype emission reflect mixed compiler environments, which can interact awkwardly with modern headers if both are included inconsistently. The GNU-extension flags are also feature-macro-gated, so code depending on `FNM_CASEFOLD` or `FNM_LEADING_DIR` must compile in the right feature environment.

## Test/build signals
The header's main build signal is avoiding prototype or macro conflicts with system headers. Validation should include compile checks with and without GNU feature macros and behavior tests for slash, leading-dot, and case-folding semantics. Because the file only declares the API, link-time coverage must ensure the selected C library or support library provides `fnmatch`.
