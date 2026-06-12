# Research: sources/gcc/gcc/analyzer/checker-path.h

## Purpose
This header declares the analyzer’s concrete diagnostic path type, which stores `checker_event` objects and adapts them to GCC’s generic diagnostic-path interface.

## Important APIs/Data Structures
- `class checker_path : public diagnostics::paths::path`
- Path-interface overrides:
  - `num_events`, `get_event`
  - `num_threads`, `get_thread`
  - `same_function_p`
- Analyzer-specific helpers for:
  - event ownership and mutation
  - region-creation event insertion
  - emission preparation and location fixups
  - setjmp-event bookkeeping
  - inlined-call reconstruction
- Members:
  - `const extrinsic_state &m_ext_state`
  - single `simple_diagnostic_thread m_thread`
  - `auto_delete_vec<checker_event> m_events`
  - setjmp event-id map
  - optional `logger *`

## Control Flow
- The header mainly defines the path contract and inlined trivial accessors.
- Event preparation is explicitly ordered so later events can refer to earlier event IDs.

## Dependencies
- Includes `checker-event.h` and `simple-diagnostic-path.h`.
- Uses `extrinsic_state`, `pending_diagnostic`, `region`, `region_model`, `event_loc_info`, and `exploded_node`.

## Integration Points
- This is the central container passed through analyzer diagnostic emission.
- Events, pending diagnostics, and SARIF/state-graph generation all flow through this object.

## Risks
- Single-thread assumptions are explicit in the API and storage.
- The path owns raw event pointers through `auto_delete_vec`, so mutation helpers must preserve ownership discipline.

## Test/Build Signals
- Compile-time override coverage ensures compatibility with the generic diagnostics path interface.
- The explicit logging hook and mutation APIs support stepwise debugging of path simplification and augmentation.
