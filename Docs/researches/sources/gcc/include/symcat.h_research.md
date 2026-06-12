# Research: sources/gcc/include/symcat.h

## Purpose
This header provides preprocessor utilities for token concatenation and stringification across ANSI and traditional C preprocessors. It is infrastructure for macro metaprogramming rather than runtime code.

## Important APIs/Data Structures
The core macros are `CONCAT2` through `CONCAT6`, `STRINGX`, `XCONCAT2` through `XCONCAT6`, and `XSTRING`. The `X*` variants add an expansion layer so that macro arguments are expanded before concatenation or stringification when the preprocessor supports it.

## Control Flow
All behavior happens in the preprocessor. Under `__STDC__`, `ALMOST_STDC`, or `HAVE_STRINGIZE`, the header uses `##` and `#`. Otherwise it falls back to comment-splicing concatenation and a limited stringification form. `XSTRING` is specifically documented as the indirection layer that turns a macro value into its expanded string form.

## Dependencies
There are no includes or runtime dependencies. The only dependency is the host preprocessor feature set.

## Integration Points
This header integrates into code generators, symbol-name construction, asm glue, and other macro-heavy portability layers where symbol names or string constants must be derived from macro parameters.

## Risks
Traditional-C fallback behavior is weaker and has whitespace sensitivity; the file explicitly warns not to pass extra spaces to `CONCATn` macros in that mode. Stringification of expanded macros only works reliably in the ANSI-style branch, so portability assumptions can break silently on unusual preprocessors.

## Test/Build Signals
The feature-test macros and dual implementations are clear build signals. Useful verification includes preprocessing-only tests that confirm concatenation, expansion, and stringification behavior in both modern and fallback configurations.
