# Research: sources/gcc/gcc/analyzer/exploded-path.h

## Purpose
Declares the analyzer's lightweight path container for a sequence of exploded-graph edges, including per-edge diagnostic-state and optional state-transition metadata.

## Important APIs/Data Structures
- `exploded_path::element_t`: stores `m_eedge`, source/destination `diagnostic_state`, and cloned `state_transition`.
- `exploded_path`: owns `std::vector<element_t> m_elements` and exposes path operations.
- Public methods: `length`, `find_stmt_backwards`, `get_final_enode`, dump variants, `maybe_log`, `feasible_p`, `append_edge`, and `reverse`.
- `shortest_exploded_paths`: alias over generic `shortest_paths<eg_traits, exploded_path>`.

## Control Flow
- Paths are accumulated edge-by-edge with `append_edge` or produced by shortest-path/feasible-graph code.
- Consumers can reverse direction, search backwards for statements, validate path feasibility, and emit debug representations.
- Copy semantics clone `state_transition` objects to preserve ownership and avoid aliasing.

## Dependencies
- Includes `exploded-graph.h`, `checker-event.h`, and `state-transition.h`.
- Uses `diagnostic_state`, `feasibility_problem`, `engine`, and STL `vector`/`unique_ptr`.

## Integration Points
- Serves as the path format passed between exploded-graph analysis, feasible-path reasoning, and checker-path emission.
- Supports shortest-path reconstruction through the `shortest_exploded_paths` alias.

## Risks
- Header exposes mutable `m_elements` directly, so invariants rely on disciplined callers.
- Copy assignment clones transitions but overwrites existing pointers; callers must avoid depending on identity stability.
- `get_final_enode` assumes non-empty paths.

## Test/Build Signals
- Analyzer-only API surface; behavior is primarily validated by consumers in diagnostics and feasibility checks.
- Copy/clone behavior and path search logic are natural regression-test targets even though tests are not defined in this header.
