# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/LRijkstra.ml

## Purpose
Implements Menhir's `--list-errors` analysis by finding a minimal terminal sentence that triggers an error in each reachable state.

## Important APIs/data structures
The file exposes `Run(X)` with verbosity and optional CSV statistics output. Internally it uses `LRijkstraCore.Run` as a precomputation oracle, `Astar.Make` configured as Dijkstra, a `domain` set of states already assigned an example error, `reachable` state tracking, and `data` triples `(start_nonterminal, word, validated_target)`.

## Control flow
The module first records start time and runs the core reachability analysis. It then defines a graph whose nodes are `(state, lookahead)` pairs and whose edges are terminal transitions or nonterminal transitions justified by `Core.query`. The forward search records each discovered node, validates newly found error-triggering paths with `ReferenceInterpreter.check_error_path`, stores one witness per state, sorts results, and prints `.messages` entries. Final blocks report verbosity metrics and optionally append a CSV line.

## Dependencies
Heavy external dependencies include `Grammar`, `Default`, `LRijkstraCore`, `Astar`, `ReferenceInterpreter`, `Interpret`, `Time`, `Settings`, `Unix`, and automaton maps.

## Integration points
This is a top-level analysis used by Menhir's CLI. It builds directly on `LRijkstraCore` and relies on grammar/automaton infrastructure outside this subset.

## Risks
Analysis quality depends on ignoring the `error` token and on the correctness of the core reachability oracle. Validation is defensive but exits the process on internal inconsistency. Search cost can still be large on big grammars.

## Test/build signals
The file comments note it is compiled with `-noassert` by default for performance. Practical signals are successful `.messages` output, consistent validation against the reference interpreter, and optional statistics lines in CSV output.
