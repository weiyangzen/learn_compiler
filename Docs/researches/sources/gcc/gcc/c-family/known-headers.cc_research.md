# Research: sources/gcc/gcc/c-family/known-headers.cc

## Purpose
This file maps common C and C++ standard-library names to likely missing headers and emits deferred diagnostics that suggest `#include` directives or command-line options. It is a diagnostics support module, not a parser or semantic checker.

## Important APIs/Data Structures
- `enum stdlib { STDLIB_C, STDLIB_CPLUSPLUS, NUM_STDLIBS }`
- `struct stdlib_hint { const char *name; const char *header[NUM_STDLIBS]; }`
- Lookup helpers:
  - `get_string_macro_hint`
  - `get_stdlib_header_for_name`
  - `get_c_stdlib_header_for_name`
  - `get_cp_stdlib_header_for_name`
  - `get_c_stdlib_header_for_string_macro_name`
  - `get_cp_stdlib_header_for_string_macro_name`
- Deferred-diagnostic implementations:
  - `suggest_missing_header`
  - `suggest_missing_option`
  - `macro_like_function_used`

## Control Flow
- Header lookup is table-driven:
  - special-case string-format macros via `get_string_macro_hint`
  - otherwise scan a static `stdlib_hint` table keyed by identifier spelling
  - gate some names on language mode, such as C99/C++11 support
- The deferred-diagnostic classes store context during lookup time and emit notes from destructors unless suppressed.
- `suggest_missing_header::~suggest_missing_header` also attaches an include fix-it to the diagnostic location.

## Dependencies
- `c-family/c-common.h` for language-mode flags like `flag_isoc99` and `cxx_dialect`
- `c-family/name-hint.h` for `deferred_diagnostic`
- `gcc-rich-location.h` for fix-it-capable locations
- `opts.h` and command-line option tables

## Integration Points
- Intended to be used by fuzzy-name or undeclared-name diagnostics when GCC can infer a likely header or option.
- Pairs naturally with `name_hint` from `name-hint.h`, where a string suggestion and a deferred note can travel together.
- Supports both C and C++ header naming conventions, including `<stdio.h>` vs `<cstdio>`.

## Risks
- The mapping is intentionally incomplete and heuristic, so it may miss legitimate headers or suggest a standard header when a project-local header actually owns the symbol.
- Destructor-driven note emission is convenient but can be subtle if object lifetime changes.
- Language-mode gating means the same identifier can produce different hints depending on standard flags.

## Test/Build Signals
- Build signal is straightforward compilation against diagnostics and option tables.
- Good functional signals are diagnostics tests for undeclared identifiers, missing standard headers, missing feature macros, and function-like macro misuse notes.
