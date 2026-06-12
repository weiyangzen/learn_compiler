# Research: sources/flex/src/dfa.c

## Purpose
This file contains the core NFA-to-DFA subset-construction logic for flex, along with diagnostics for backing up, dangerous trailing context, state dumps, and transition partitioning. It is central to scanner generation performance and correctness.

## Important APIs/data structures
- Public core functions in this subset: `increase_max_dfas()` and `ntod()`.
- Internal helpers: `check_for_backing_up`, `check_trailing_context`, `dump_associated_rules`, `dump_transitions`, `epsclosure`, `snstods`, `symfollowset`, and `sympartition`.
- Uses many global automaton tables such as `base`, `def`, `dfasiz`, `dhash`, `dss`, `dfaacc`, `ecgroup`, and `nultrans`.

## Control flow
- `ntod()` initializes working sets, configures NUL-transition strategy, and creates initial DFA states.
- It repeatedly converts NFA state sets into canonical DFA states, partitions outgoing symbols, and records transition tables according to the selected compression mode.
- Diagnostic helpers identify non-accepting backing-up states and dangerous variable trailing-context combinations.
- `increase_max_dfas()` grows all state-indexed global tables together when the DFA count exceeds current capacity.

## Dependencies
- Depends on `flexdef.h`, `tables.h`, and many globals filled by earlier regex/NFA construction phases.

## Integration points
- Produces table structures later serialized by `gen.c`.
- Consumes character/equivalence class results from `ccl.c` and `ecs.c`.
- Feeds reporting paths used by debugging and backup analysis options.

## Risks
- Algorithmic complexity and global mutable state make this file sensitive to subtle invariants.
- Special-case handling for NUL transitions, full tables, full-speed tables, and backing-up diagnostics creates many mode-dependent paths.
- Reallocation across parallel global arrays must stay perfectly synchronized.

## Test/build signals
- Extensive comments around table-shape choices show performance characteristics are treated as first-class design constraints.
- The explicit support for backing-up reports indicates generator diagnostics are considered part of the product, not an afterthought.
