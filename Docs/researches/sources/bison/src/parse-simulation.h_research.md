# Research: sources/bison/src/parse-simulation.h

## Purpose
`parse-simulation.h` declares the parser-simulation API used by Bison's unifying counterexample search. It documents the conceptual model of simulated parser states and exposes the operations needed to explore parser behavior around conflicts.

## Important APIs/Data Structures
- Forward declaration `typedef struct parse_state parse_state;` hides implementation details.
- `typedef gl_list_t parse_state_list;` standardizes collections of simulated states.
- The inline helper `parse_state_list_next()` wraps `gl_list_iterator_next()` with typed output and iterator cleanup.
- Core APIs include:
  - creation: `new_parse_state`,
  - hashing/comparison: `parse_state_hasher`, `parse_state_comparator`,
  - memory management: `parse_state_retain`, `parse_state_free_contents_early`, `free_parse_state`,
  - inspection: `parse_state_completed_steps`, `parse_state_derivation_completed`, `parse_state_derivation`, `parse_state_head`, `parse_state_tail`, `parse_state_length`, `parse_state_depth`, `parse_state_lists`,
  - simulation: `simulate_transition`, `simulate_production`, `simulate_reduction`, `parser_prepend`,
  - debugging: `print_parse_state`.

## Control Flow
- The header documents the intended state evolution model: transitions append state-items and derivations, productions append only state-items, reductions pop stack suffixes and replace them with lhs derivations, and prepend operations extend the head when simulation begins from an interior item.
- Callers are expected to:
  - seed a state with `new_parse_state`,
  - repeatedly apply simulation functions,
  - retain/free states according to container ownership,
  - materialize concrete lists only when needed through `parse_state_lists`.

## Dependencies
- Requires `stdio.h`, `gl_xlist.h`, `derivation.h`, and `state-item.h`.
- Public signatures depend on types such as `state_item_list`, `derivation_list`, `symbol_number`, and `bitset`.
- The header assumes GNU lib list semantics for list ownership and iteration.

## Integration Points
- Included by code that performs conflict exploration or prints/debugs simulated parser states.
- The opaque type boundary keeps most implementation details in `parse-simulation.c`, but callers still depend on matching container ownership rules and the free hook semantics.
- It bridges low-level automaton items with higher-level derivation search code.

## Risks
- The API exposes enough ownership-sensitive operations that misuse is easy: callers must understand when simulation results retain states and when freeing chunk contents early is safe.
- Because `parse_state_list` is just `gl_list_t`, type safety is mostly conventional rather than enforced.
- The header-level documentation is essential; ignoring the prepend/reduction model would lead to incorrect search logic in callers.

## Test/Build Signals
- Build success requires all dependent automaton and derivation types to remain compatible with these signatures.
- Good behavioral tests cover list iteration, state equality/hash stability, and all four simulation operations under nullable and reverse-edge scenarios.
- Debug traces via `print_parse_state()` provide a direct sanity check when integrating new search behavior.
