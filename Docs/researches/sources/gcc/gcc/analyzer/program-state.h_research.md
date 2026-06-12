# Research: sources/gcc/gcc/analyzer/program-state.h

## Purpose
`program-state.h` declares the analyzer's abstract-state representation and the checker-state storage layered on top of the region model.

## Important APIs/data structures
- `extrinsic_state`: container for checker state machines, logger, and engine/model-manager access.
- `sm_state_map`:
  - `entry_t` stores a checker state plus origin svalue,
  - sparse `hash_map<const svalue*, entry_t>`,
  - per-checker global state,
  - APIs for querying, updating, purging, hashing, comparison, merging, and call-summary replay.
- `program_state`:
  - `region_model *m_region_model`,
  - `auto_delete_vec<sm_state_map> m_checker_states`,
  - `bool m_valid`.
- `state_change_visitor`: callback interface for traversing checker-state differences.

## Control flow
- The header defines the abstraction boundary:
  - `region_model` owns memory/value/constraint state,
  - `sm_state_map` owns sparse checker states per svalue,
  - `program_state` combines the two and exposes prune/merge/replay/leak-detection operations.
- `can_purge_p` shows an important policy decision: bindings cannot be dropped if any checker marks the svalue's state as non-purgeable.
- `detect_leaks` is a static cross-state analysis hook rather than a method on one instance, emphasizing that leaks are detected at transitions.
- `replay_call_summary` exists at both `sm_state_map` and `program_state` level, mirroring summary replay across the layered state representation.

## Dependencies
- Depends on text-art widget headers for dump/render support and on `analyzer/store.h` for region/svalue infrastructure.

## Integration points
- Consumed directly by operation execution, diagnostic generation, summary replay, merge logic, and debugging builtins.
- `state_change_visitor` provides a hook for code that wants semantic diffs between states without manually traversing maps.

## Risks
- The header exposes many internal details, including raw ownership and direct member access patterns used by neighboring analyzer code.
- `m_valid` is a coarse validity bit; users need to preserve it consistently across copies, merges, and summary replay.
- Because checker maps and region-model constraints interact via equivalence classes and inheritance, callers must use the provided APIs rather than ad hoc mutation.

## Test/build signals
- Interface-oriented header; concrete validation lives in `program-state.cc`.
- Presence of dump/JSON/graph APIs suggests this type is a primary debugging and serialization surface for analyzer developers.
