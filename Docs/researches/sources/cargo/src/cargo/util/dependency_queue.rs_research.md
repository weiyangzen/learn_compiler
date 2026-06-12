# Research: sources/cargo/src/cargo/util/dependency_queue.rs

## Purpose
This file implements a dependency-aware work queue for Cargo scheduling. It tracks which nodes are ready to build, supports dependencies on specific node outputs, and prioritizes ready work by transitive downstream cost.

## Important APIs/data structures
- `DependencyQueue<N, E, V>`:
  - `dep_map`: remaining dependencies plus payload for each node.
  - `reverse_dep_map`: static reverse edges keyed by node and edge/output.
  - `priority`: computed scheduling priority.
  - `cost`: estimated per-node build cost.
- Methods:
  - `new` / `default`
  - `queue`
  - `queue_finished`
  - `dequeue`
  - `finish`
  - `is_empty`
  - `len`.

## Control flow
Callers enqueue all nodes with their dependency `(node, edge)` pairs and cost estimates, then call `queue_finished` to compute priorities by traversing reverse dependencies transitively. `dequeue` selects any currently dependency-free node with the highest aggregated downstream cost. `finish(node, edge)` removes that satisfied dependency from dependents and returns the subset that just became runnable.

## Dependencies
Only standard `HashMap`, `HashSet`, and `Hash` traits are used.

## Integration points
This is a general-purpose scheduler utility for Cargo build planning, particularly useful when one unit can unblock consumers before all of its outputs are complete.

## Risks
- Cycles are detected only indirectly by an assertion during recursive priority computation.
- `queue` asserts nodes are unique, so callers must deduplicate before insertion.
- Priority is heuristic and depends entirely on caller-supplied cost estimates.

## Test/build signals
The file includes unit tests covering deep-first ordering with equal costs and highest-cost prioritization, which validate the intended scheduling strategy.
