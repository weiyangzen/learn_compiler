# Research: sources/bison/src/parse-simulation.c

## Purpose
`parse-simulation.c` implements parser-state simulation for Bison's counterexample and conflict-analysis machinery. It models parser progress as a persistent tree of `parse_state` chunks, then simulates transitions, productions, reductions, and reverse-prepend steps to explore derivations around conflicts.

## Important APIs/Data Structures
- `struct parse_state` stores:
  - a chunked `state_item` path,
  - a parallel chunked derivation list,
  - `parent` for structural sharing,
  - `reference_count`,
  - `depth`,
  - `prepend` and `free_contents_early` control flags.
- Creation and lifecycle APIs:
  - `new_parse_state`,
  - `parse_state_retain`,
  - `parse_state_free_contents_early`,
  - `free_parse_state`.
- Equality/indexing helpers:
  - `parse_state_hasher`,
  - `parse_state_comparator`,
  - `parse_state_completed_steps`,
  - getters for head/tail/length/depth/derivation.
- Simulation entry points:
  - `simulate_transition`,
  - `simulate_production`,
  - `simulate_reduction`,
  - `parser_prepend`.
- Utility reconstruction API `parse_state_lists` materializes the logical stack and derivation lists from the chunked tree.

## Control Flow
- `new_parse_state()` seeds a state with one `state_item` and a dot derivation.
- Copy-on-write simulation is central:
  - `copy_parse_state()` clones chunk metadata, points at the parent, and allocates empty chunk lists,
  - append/prepend helpers add only delta elements to the new chunk.
- `simulate_transition()` advances along the current tail's transition edge, appends a leaf derivation, then expands nullable continuations through `nullable_closure()`.
- `simulate_production()` enumerates productions available from the tail item, filters them with `compatible()` and `production_allowed()`, appends production items, updates depth, and also runs nullable closure.
- `simulate_reduction()` reconstructs the reduced stack with `parser_pop()`, builds a composed derivation for the reduced lhs, then either shifts the goto directly or prepends reverse-production sources before shifting.
- `parser_prepend()` walks reverse edges from the head item to support simulations that must extend backward from an interior item.
- Memory is reference-counted across parent-linked states; `free_parse_state()` can aggressively free chunk contents while preserving metadata for hash-set membership.

## Dependencies
- Uses GNU lib linked-list abstractions from `gl_linked_list.h` / `gl_xlist.h`.
- Depends on parser-analysis data from `state-item.h`, `derivation.h`, `lssi.h`, and `nullable.h`.
- Uses globals such as `state_items`, `ntokens`, `nullable`, and FIRST-set helpers/macros.
- Relies on derivation constructors like `derivation_dot`, `derivation_new`, and `derivation_new_leaf`.

## Integration Points
- Intended for higher-level counterexample/conflict search code rather than the normal parse front-end.
- Consumes state-item automaton metadata built elsewhere in Bison's LR analysis pipeline.
- Exposes debug output through `print_parse_state()`, useful when validating search behavior.
- The hasher/comparator/free hooks make `parse_state` suitable for storage in generic list/set containers owned by search code.

## Risks
- The chunked persistent structure is efficient but subtle; incorrect reference counting or early-content freeing would produce use-after-free or silent search corruption.
- `parse_state_hasher()` is intentionally cheap and collision-prone; callers need a correct comparator and scalable container behavior.
- Reduction logic reconstructs lists through flatten/split operations over nested chunk lists, which is algorithmically heavier and easy to break with off-by-one mistakes.
- Comments note at least one TODO path in reverse production handling, indicating edge cases that are not fully understood.

## Test/Build Signals
- Useful validation signals are consistency checks on derivation completion, shift/production counts, and reconstructed list contents from `parse_state_lists()`.
- Conflict/counterexample features that depend on this code should exercise transition, production, reduction, and prepend paths on nullable and non-nullable grammars.
- The file tracks `allocs` and `frees` counters internally, suggesting memory-balance debugging has been important during development even though they are not surfaced externally.
