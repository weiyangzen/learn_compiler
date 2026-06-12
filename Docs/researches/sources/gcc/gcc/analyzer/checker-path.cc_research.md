# Research: sources/gcc/gcc/analyzer/checker-path.cc

## Purpose
This file implements the analyzer’s concrete diagnostic path container. It owns emitted events, supports logging and path mutation, and reconstructs missing inlined-call breadcrumbs to make emitted traces understandable to users.

## Important APIs/Data Structures
- `checker_path` methods:
  - `same_function_p`
  - `dump`, `debug`, `maybe_log`
  - `add_event`, `delete_event`, `delete_events`, `replace_event`
  - `add_region_creation_events`
  - `prepare_for_emission`
  - `fixup_locations`
  - `record_setjmp_event`, `get_setjmp_event`
  - `cfg_edge_pair_at_p`
  - `inject_any_inlined_call_events`
- Internal storage:
  - `auto_delete_vec<checker_event> m_events`
  - setjmp-origin map keyed by `exploded_node *`

## Control Flow
- `add_event` optionally logs the new event, then appends it to `m_events`.
- `prepare_for_emission` walks events in order and assigns deterministic emission IDs.
- `fixup_locations` asks the pending diagnostic to postprocess each location before final output.
- `inject_any_inlined_call_events` is the most complex routine:
  - it walks existing events
  - inspects inlining chains from locations
  - computes the new frames relative to the previous event
  - inserts synthetic `inlined_call_event`s from outermost to innermost
  - replaces `m_events` with the augmented sequence

## Dependencies
- Analyzer event types, pending diagnostics, exploded graph state, region model, supergraph, and inlining iterator APIs.
- Logging and tree pretty-print support.

## Integration Points
- This is the concrete `diagnostics::paths::path` implementation used by analyzer warnings.
- `checker-event` instances rely on it during `prepare_for_emission`, especially for setjmp/longjmp cross-references.
- Pending diagnostics use it to add region-creation context and to fix up final event locations.

## Risks
- Event insertion/removal APIs mutate ownership manually, so ordering and deletion correctness matter.
- Inlined-call reconstruction is late and location-driven; if location chains are incomplete or unusual, the synthetic path can become misleading.
- The path currently reports a single thread named `main`, so concurrency modeling would require larger structural changes.

## Test/Build Signals
- Verbose logging before and after inlined-call injection provides a strong debugging hook.
- Emitted path readability, especially around inlined frames and setjmp/longjmp, is the main behavioral signal.
