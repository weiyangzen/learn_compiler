# Research: sources/gcc/gcc/rust/resolve/rust-ice-finalizer.h

## Purpose
This header documents and declares the custom ICE finalizer used to emulate Rust's historical `break rust` Easter egg in gccrs, plus a GNU-specific `break gcc` variant.

## Important APIs/Data Structures
- Long comment block explaining the historical motivation and the exact triggering rules.
- Declaration of `funny_ice_text_finalizer(...)` in `Rust::Resolver`.
- Dependency on GCC diagnostics and linemap types.

## Control Flow
The documented intended flow is: late resolution notices `break rust` or `break gcc` in a context where the identifier does not resolve, swaps in this finalizer, emits an `ice_nobt` diagnostic, and lets the finalizer print custom output and exit.

## Dependencies
The header includes `rust-linemap.h` and `diagnostic.h`, tying it directly to GCC's diagnostics subsystem rather than to resolver-specific data structures.

## Integration Points
Although stored under `rust/resolve`, the namespace is the legacy `Rust::Resolver`, and the new 2.0 late resolver explicitly references it. This file is therefore an interoperability point between the new pass and older namespace/layout conventions.

## Risks
The behavior is intentionally surprising and non-semantic, so accidental reuse outside the Easter egg path would be undesirable. The namespace mismatch with `Resolver2_0` also makes ownership slightly harder to track.

## Test/Build Signals
This file is declaration and documentation only. Its main build signal is that downstream code can compile against the declared finalizer symbol.
