# Research: sources/gcc/contrib/uninclude

## Purpose
This shell/gawk utility reverses preprocessed standard-header expansions back into `#include <...>` directives. It is intended for simplifying preprocessed C/C++ snippets by collapsing blocks originating from standard include paths.

## Important APIs/data structures
Its effective API is stdin or file arguments plus two optional environment variables, `EXCLUDEPATT` and `INCLUDEPATT`, which become awk regex filters. The core data items inside the awk program are the `cppline` regex, the `skipping` state flag, and `lastincluded`.

## Control flow
The script invokes `gawk` with an embedded program. When it encounters a preprocessor line marker matching one of several standard-include path patterns, it emits a synthetic `#include <...>` line and enters `skipping` mode to suppress the inlined header body. It exits skipping mode when it sees a line marker returning to the previously included file, and otherwise prints non-skipped input unchanged.

## Dependencies
It depends on a shell, `gawk`, and GNU awk's `gensub` function. The path matcher is tuned to common GCC and system include directory layouts such as `usr/include`, `include/c++/<version>`, and `lib/gcc/.../include`.

## Integration points
This is a maintainer/developer convenience tool for analyzing preprocessed source. It fits workflows where GCC or another preprocessor has already emitted `#` line markers and a user wants a more readable reduced form.

## Risks
Portability is limited because it assumes `gawk` and GNU-specific regex/substitution features. The include-path heuristic is intentionally pattern-based, so nonstandard sysroot layouts or custom include directory schemes may not be recognized and will remain fully expanded.

## Test/build signals
There is no formal build integration. The main correctness signal is behavioral: feeding it a preprocessed snippet with known standard headers should replace the expanded block with a single `#include` directive while preserving surrounding user code.
