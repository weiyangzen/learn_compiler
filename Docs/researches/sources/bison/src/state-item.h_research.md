# Research: sources/bison/src/state-item.h

Purpose
- Declares the state-item graph abstraction used for counterexample search and exposes the derived graph storage built from LR states and grammar items.

Important APIs/Data Structures
- Defines `state_item`, `state_item_number`, and `state_item_list`.
- Exposes `firsts`, `nstate_items`, `state_item_map`, and `state_items`.
- Provides macros `SI_DISABLED`, `SI_PRODUCTION`, `SI_TRANSITION`, and `FIRSTS(sym)`.
- Declares lookup, init/free, pretty-print, rule lookup, production filtering, and list-iteration helpers.

Control Flow
- The intended lifecycle is initialize with `state_items_init`, perform graph queries and searches through exported arrays/helpers, then release storage with `state_items_free`.
- `state_item_index_lookup` and `state_item_lookup` define the stable mapping from `(state, offset)` to a graph node.

Dependencies
- Depends on `gram.h`, `state.h`, `bitsetv`, `gl_list`, and `hash.h`.
- Mirrors the parser automaton layout closely, especially via `state_item_map` slices keyed by `state_number`.

Integration Points
- Shared by counterexample-generation logic and any debugging/reporting code that needs to inspect the item graph rather than raw LR states.
- The inline iterator bridge makes the GL list container easier to consume from the rest of the C codebase.

Risks
- The API exposes raw global arrays and macros instead of opaque handles, so consumers can easily step outside valid slices or use stale nodes after free.
- Macro-based classification depends on `ritem` encoding details, so grammar representation changes would ripple here.

Test/Build Signals
- Build breakage would likely follow any change to state/item encoding or missing container headers.
- Sanity checks should verify mapping invariants and the disabled/production/transition classifiers.
