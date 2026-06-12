# Research: sources/cmake/Source/cmStringReplaceHelper.h

## Purpose
`cmStringReplaceHelper.h` declares a small stateful helper for regex-driven string replacement with CMake-compatible replacement escaping and optional makefile integration.

## Important APIs/Data Structures
- `cmStringReplaceHelper(std::string const& regex, std::string replace_expr, cmMakefile* makefile = nullptr)`: constructs and pre-parses the replacement plan.
- `bool IsRegularExpressionValid() const`: exposes whether the compiled regex is valid.
- `bool IsReplaceExpressionValid() const`: exposes whether the replacement expression parsed successfully.
- `bool Replace(cm::string_view input, std::string& output)`: performs the actual scan-and-rewrite operation.
- `std::string const& GetError()`: returns the last parse or replace error string.
- Private `RegexReplacement` stores either:
  - a literal string chunk, or
  - an integer capture-group reference.

## Control Flow
- No executable control flow exists in the header, but the API shape implies a two-phase usage model:
  - construct and validate,
  - then call `Replace(...)`.
- Validation and execution are intentionally separated, letting callers distinguish regex compilation errors from replacement-expression parsing errors.

## Dependencies
- `cm/string_view` for zero-copy input handling.
- `cmsys/RegularExpression.hxx` for the compiled regex engine.
- Forward declaration of `cmMakefile` keeps the interface light.
- Standard containers and strings for internal replacement-token storage.

## Integration Points
- The optional `cmMakefile*` links replacement execution to CMake policy lookup and regex match variable storage.
- This helper is reusable from higher-level string APIs that want CMake replacement semantics without embedding parsing logic directly.
- The private tokenized replacement representation is the main abstraction boundary between parse-time and execution-time logic.

## Risks
- The header exposes mutable internal state through `GetError()` semantics and validation flags, so callers must respect object lifetime and sequencing.
- `GetError()` is non-const, which slightly weakens const-correctness expectations for readers of the interface.
- Since the replacement-token format is private, any future expansion of supported escapes will require coordinated implementation and caller expectation updates.

## Test/Build Signals
- The interface is narrow and deterministic, which is a good fit for unit-style tests that construct helpers directly.
- The forward declaration of `cmMakefile` and the absence of broad includes signal an intent to keep compile coupling low.
- There are no conditional-compilation branches in the header; platform and policy variation are deferred to the implementation.
