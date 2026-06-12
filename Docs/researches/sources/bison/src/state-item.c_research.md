# Research: sources/bison/src/state-item.c

Purpose
- Builds and maintains the derived graph of `(state, item)` search nodes used for counterexample generation, including transition edges, production edges, propagated lookaheads, FIRST sets, and pruning of dead paths.

Important APIs/Data Structures
- Owns `nstate_items`, `state_item_map`, `state_items`, and `firsts`.
- `state_item` nodes carry the owning LR state, the pointed grammar item, a transition target index, production-edge bitsets, reverse-edge bitsets, and a lookahead bitset.
- Exposes `state_item_lookup`, `state_items_init`, `state_items_free`, `state_item_print`, `state_item_rule`, and `production_allowed`.

Control Flow
- `state_items_init` orchestrates the pipeline: `init_state_items`, `init_trans`, `init_prods`, `gen_lookaheads`, `init_firsts`, and `prune_disabled_paths`.
- `init_state_items` enumerates kernel items and closure production items for each LR state, building a dense `state_items` array and mapping states to slices within it.
- `init_trans` hashes transitions by accessing symbol so it can connect each item to the corresponding advanced item in the destination state.
- `init_prods` maps nullable closure productions by LHS and attaches production edges from items whose dot precedes a nonterminal.
- `gen_lookaheads` back-propagates reduction lookahead sets along reverse transition paths so non-reduction state-items inherit useful lookahead context.
- `prune_state_item` and `prune_disabled_paths` recursively disable graph regions that are only reachable through disabled parser transitions.

Dependencies
- Uses `closure.h`, `nullable.h`, `state.h`, `gram.h`, `gl_list` containers, `hash.h`, and `bitset`/`bitsetv`.
- Reads parser automaton globals such as `states`, `nstates`, `rules`, `ritem`, `itemset`, and reduction lookahead tables.

Integration Points
- Supplies the search graph used by counterexample generation and conflict analysis rather than by the parser runtime itself.
- `production_allowed` integrates precedence and associativity from symbol metadata to constrain search expansion decisions.
- Trace mode `trace_cex` prints the graph and FIRST sets for debugging.

Risks
- The graph is derived from several global parser structures; if any of them are partially initialized, this module can silently build inconsistent search state.
- Memory usage can be large because every state-item can carry sparse bitsets over the full `nstate_items` universe.
- Path pruning mutates graph connectivity in place, so callers must not expect the original derived graph after initialization.

Test/Build Signals
- Build depends on the counterexample support stack, GL list implementation, and grammar/automaton globals.
- Useful tests exercise disabled transitions, closure production edges, lookahead propagation, FIRST-set computation, and precedence-based `production_allowed` filtering.
