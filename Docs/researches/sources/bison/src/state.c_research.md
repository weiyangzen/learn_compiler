# Research: sources/bison/src/state.c

Purpose
- Implements the core LR state storage for Bison: transitions, reductions, error-token sets, state allocation, state hashing by LR core, reporting, and reachability pruning.

Important APIs/Data Structures
- Owns `nstates`, `final_state`, and the global `states` array.
- Defines helpers to allocate `transitions`, `errs`, and `reductions` structures and to attach them to a `state`.
- Exposes `state_new`, `state_new_isocore`, transition/reduction/error setters, lookahead printers, hash-table operations, and `state_remove_unreachable_states`.

Control Flow
- `state_new` allocates a variable-sized `state`, assigns a fresh number, copies its core items, and inserts it into the hash table keyed by those items.
- `state_new_isocore` clones the structural automaton data from another state without inserting into the state hash.
- `state_hash_lookup` constructs a temporary probe state and finds an existing state with the same core items.
- `state_remove_unreachable_states` recursively marks states reachable from `states[0]`, compacts surviving states to the front of the global array, renumbers them, and frees unreachable ones.
- `states_free` tears down closures and frees every remaining state object.

Dependencies
- Includes `closure.h`, `complain.h`, `gram.h`, `print-xml.h`, `getargs.h`, and `hash.h`.
- Uses `symbols` for transition printing and `bitset` for reachability tracking.

Integration Points
- Forms the primary automaton representation consumed by lookahead computation, conflict resolution, table packing, XML/debug reporting, and counterexample generation.
- The lookahead print functions are directly used by textual and XML reports.

Risks
- Many APIs assume one-time setters (`aver(!s->transitions)` and similar), so repeated initialization is treated as a hard logic bug.
- The hash compares only core items, not decorations, which is correct for LR core identity but easy to misunderstand during later extensions.
- Reachability pruning rewrites state numbers in place, so dependent data must be updated using the returned old-to-new map.

Test/Build Signals
- Build requires the automaton and closure subsystems plus XML/report helpers.
- Good tests cover state deduplication via the hash, transition lookup, lookahead printing, and unreachable-state removal with number remapping.
