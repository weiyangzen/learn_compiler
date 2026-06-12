# Research: sources/gcc/gcc/analyzer/event-loc-info.h

## Purpose
`event-loc-info.h` defines the compact location payload used by analyzer path events and final diagnostics. It standardizes how an event carries source location, function identity, and call-stack depth so later path rendering and warning emission can use consistent provenance data.

## Important APIs/data structures
- `struct event_loc_info` contains three fields:
  - `location_t m_loc`
  - `tree m_fndecl`
  - `int m_depth`
  These capture source coordinate, function declaration, and logical stack depth respectively (lines 28-40).
- Constructors:
  - explicit field constructor `event_loc_info(location_t, tree, int)` (lines 30-32)
  - declaration-only constructors from `exploded_node *` and `program_point &` (lines 34-35)
- `event_loc_info_for_function_entry(const program_point&, const state_transition_at_call *)` is a helper for computing function-entry event locations, likely using both the callee point and call-transition context. That behavior is inferred from the signature because the implementation is not in the listed files (lines 42-44).

## Control flow
This header itself has no executable flow, but the listed implementation files show how the type participates in larger flows:
1. `pending_location` embeds `event_loc_info` for final warning placement (`diagnostic-manager.h`, lines 63-69).
2. `engine.cc` constructs `event_loc_info` for tainted-callback events and leak-location fixups.
3. `diagnostic-manager.cc` constructs new `event_loc_info` objects while building emission paths for globals, stack regions, heap regions, consolidated CFG events, and final-node events.

So `event_loc_info` acts as a transport object passed through path-building rather than an active controller.

## Dependencies
- The type depends on GCC core types `location_t` and `tree`, plus analyzer types `exploded_node`, `program_point`, and `state_transition_at_call` via declarations expected from surrounding includes.
- The header intentionally avoids including heavy analyzer headers directly; it is meant to stay lightweight and reusable across checker-path and diagnostic code.

## Integration points
- Used by `pending_location` as the canonical warning location bundle.
- Used by event constructors in `engine.cc` and `diagnostic-manager.cc` whenever a `checker_event` needs stable source/function/depth metadata.
- The function-entry helper suggests dedicated integration with call/entry events, where the displayed location may differ from the raw callee entry block.

## Risks
- The structure is intentionally small and unvalidated in this header, so callers must populate consistent `m_loc`, `m_fndecl`, and `m_depth` values.
- Because the constructor implementations from `exploded_node`/`program_point` are elsewhere, behavior such as how stack depth is normalized is not visible here; consumers rely on those out-of-line definitions staying consistent.
- If callers choose the wrong constructor or supply mismatched function/depth data manually, path rendering can become confusing even if analysis is otherwise correct.

## Test/build signals
- This header is a low-level shared type, so its main build signal is successful inclusion across analyzer components.
- The presence of dedicated conversion constructors and a function-entry helper indicates it is expected to be exercised broadly in path-rendering tests, even though the header itself embeds no assertions or diagnostics.
