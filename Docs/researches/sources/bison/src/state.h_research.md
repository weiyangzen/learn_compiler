# Research: sources/bison/src/state.h

Purpose
- Defines Bison's in-memory LR automaton types and declares the operations for building, querying, hashing, and freeing states.

Important APIs/Data Structures
- Defines `state_number`, `transitions`, `errs`, `reductions`, and `struct state`.
- Provides transition classification macros such as `TRANSITION_SYMBOL`, `TRANSITION_IS_SHIFT`, `TRANSITION_IS_GOTO`, `TRANSITION_IS_ERROR`, `TRANSITION_DISABLE`, and `FOR_EACH_SHIFT`.
- Declares the full state-management API, the global `states` array, `nstates`, and `final_state`.

Control Flow
- The header documents the expected automaton model: states own core items, outgoing transitions, reduction sets, optional error-token sets, and consistency/conflict-report fields.
- The exported lifecycle spans creation, population of transitions/reductions/errors, lookup by core in the hash, reachability pruning, and final cleanup.

Dependencies
- Depends on `bitset`, `gram.h`, and `symtab.h`.
- Encodes assumptions about item ordering and the existence of special symbols like `errtoken`.

Integration Points
- This is the central type contract for modules such as table generation, conflict analysis, lookahead computation, state-item graph construction, and XML/report emitters.
- The transition macros are used pervasively to interpret parser actions at a structural level.

Risks
- The flexible-array layouts for `transitions`, `errs`, `reductions`, and `state` are efficient but easy to misuse if sizes are miscomputed.
- State numbering is mutable after reachability pruning, so external caches need explicit remapping.

Test/Build Signals
- Build breakage here would be broad because many parser-generation modules depend on this header.
- Structural tests should verify macro semantics, memory layout assumptions, and the documented distinction between shifts, gotos, and disabled transitions.
