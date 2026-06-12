# Research: sources/bison/src/closure.h

- Purpose: Declares the closure engine used to expand an LR kernel/core item set into the full item set relevant for automaton construction.
- Important APIs/data structures: `closure_new`, `closure`, `closure_free`, and globals `itemset` and `nitemset`.
- Control flow: Clients initialize closure support once, call `closure(items, n)` for each sorted core, then read the resulting sorted `itemset`/`nitemset` pair before eventually freeing shared working storage.
- Dependencies: `gram.h` for `item_index`.
- Integration points: Forms part of the LR state-construction pipeline and shares the resulting expanded item set through globals rather than a returned object.
- Risks: The interface requires callers to honor sorted-core preconditions and to treat `itemset`/`nitemset` as mutable global state, which limits reentrancy.
- Test/build signals: The comments define the expected sorted-input and sorted-output behavior that callers rely on when constructing LR states.
