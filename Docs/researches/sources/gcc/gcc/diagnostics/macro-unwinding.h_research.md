# Research: sources/gcc/gcc/diagnostics/macro-unwinding.h

## Purpose
`macro-unwinding.h` declares the text-oriented hooks for macro-expansion-aware diagnostic finalization.

## Important APIs/Data Structures
- `virt_loc_aware_text_finalizer(text_sink&, const diagnostic_info*)` is the high-level finalizer entry point.
- `maybe_unwind_expanded_macro_loc(text_sink&, location_t)` exposes the lower-level location-based helper.
- `diagnostic_info` is forward-declared to keep the header lightweight.

## Control Flow
Callers either provide a whole `diagnostic_info` to the finalizer or directly pass a `location_t` to the helper. The implementation decides whether the location came from macro expansion and, if so, emits nested notes through the text sink.

## Dependencies
The declarations depend on `text_sink`, `location_t`, and `diagnostic_info` being available through surrounding includes in translation units that include this header.

## Integration Points
Front ends hook `virt_loc_aware_text_finalizer` into their diagnostic finalization pipeline. Path rendering code can call the lower-level helper directly when a single event location needs expansion context.

## Risks
- The API is deliberately text-centric; users expecting sink-agnostic behavior need parallel implementations elsewhere.
- Because the header forward-declares types instead of including them, include-order mistakes can surface in clients.

## Test/Build Signals
Behavior is exercised indirectly by `macro-unwinding.cc` consumers rather than by tests in the header itself. Successful builds confirm the forward declarations still match the concrete types used by diagnostics sinks and contexts.
