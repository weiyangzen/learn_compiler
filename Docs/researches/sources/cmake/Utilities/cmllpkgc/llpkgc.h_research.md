# Research: sources/cmake/Utilities/cmllpkgc/llpkgc.h

## Purpose
This header defines the public `llpkgc` API exposed to downstream code. It declares the parser type alias, callback signatures, configuration structure, error codes, and all exported lifecycle and inspection functions.

## Important APIs/Data Structures
- `typedef llpkgc__internal_t llpkgc_t;` exposes the parser type as a public alias over the generated internal state structure.
- `llpkgc_settings_t` is the user-supplied callback table. It separates span callbacks (`on_key`, `on_value_literal`, `on_value_variable`) from structural callbacks (`on_line_begin`, `on_keyword_complete`, `on_variable_complete`, `on_value_*_complete`, `on_pkgc_complete`).
- `llpkgc_errno_t` defines the parser error model: `PCE_OK`, `PCE_INTERNAL`, `PCE_PAUSED`, `PCE_USER`, and `PCE_UNFINISHED`.
- Exported functions cover initialization, reset, settings initialization, incremental execution, finalization, pause/resume, and error inspection.

## Control Flow
- The header itself is declarative, but its comments define the intended call sequence: initialize settings, initialize the parser, call `llpkgc_execute` one or more times, optionally pause/resume, and finish with `llpkgc_finish`.
- Documentation notes that non-pause errors are sticky until `llpkgc_init` or `llpkgc_reset` is called, which is a key control-flow contract enforced by the implementation.

## Dependencies
- Standard `stddef.h`.
- Internal layout from `llpkgc__internal.h`, which means the public API is not truly opaque.

## Integration Points
- Any caller embedding the parser includes this header, fills a `llpkgc_settings_t`, and links against the `cmllpkgc` library built by the adjacent CMake file.
- Because `llpkgc_t` aliases the internal struct, advanced callers can attach context in `parser->data`, but they are also exposed to implementation details.

## Risks
- The public header depends on the internal header, so ABI and API stability are tightly coupled to generated-state layout.
- Settings lifetime is explicitly caller-owned and must outlive the parser, which is easy to misuse.
- The pause/error contract is subtle: some callbacks are documented to return `PCE_PAUSED`, while span callbacks document `0`, `-1`, and `PCE_USER` semantics.

## Test/Build Signals
- Compilation against C and C++ callers is supported through `extern "C"` guards and export macros.
- Since this is the front-door contract, downstream tests should focus on callback ordering, sticky errors, resume semantics, and incremental chunk handling rather than direct state inspection.
