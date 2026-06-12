# Research: sources/cmake/Utilities/cmllpkgc/llpkgc__internal.h

## Purpose
This header defines the internal parser state layout shared between the generated engine and the public wrapper. It is the narrow structural contract that makes `llpkgc_t` work as both a public parser handle and the concrete storage for the internal state machine.

## Important APIs/Data Structures
- `llpkgc__internal_t` contains parser execution state: `_current` for the active state, `_index` and span-tracking fields, sticky error fields (`error`, `reason`, `error_pos`), user data and settings pointers, plus `unfinished_` and `escaped_` flags.
- Function declarations `llpkgc__internal_init` and `llpkgc__internal_execute` are the generated engine's initialization and execution entry points.

## Control Flow
- The header is declarative, but the field set implies the engine's control-flow model: `_current` stores resumable state, `_span_pos0` and `_span_cb0` track active token spans across chunk boundaries, and `unfinished_`/`escaped_` carry cross-callback semantic state used by `llpkgc.c`.

## Dependencies
- Standard `stdint.h`.
- Both `llpkgc.c` and `llpkgc__internal.c` depend on this exact layout.

## Integration Points
- `llpkgc.h` includes this file and publicly aliases `llpkgc_t` to `llpkgc__internal_t`, so the internal struct escapes into consumer-visible API.
- The generated engine writes these fields directly; the public wrapper interprets several of them to implement finish, pause, and error-reporting behavior.

## Risks
- Layout changes are high impact because they affect both generated code and the public API alias.
- Several fields are `void*` rather than typed pointers, which keeps generation simple but weakens compiler checking.
- The public exposure of internal fields increases the chance that downstream code will accidentally depend on implementation details.

## Test/Build Signals
- This file is small, so compile success mostly validates that wrapper and engine stay structurally aligned.
- Any parser corruption, bad resume behavior, or span-callback mismatch in runtime tests is likely to implicate this layout contract.
