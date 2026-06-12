# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/LRijkstraCore.ml

## Purpose
Computes the expensive core reachability relation used by `--list-errors`: exactly which terminal words permit taking nonterminal edges under particular lookahead assumptions.

## Important APIs/data structures
The `Run(X)` functor defines pseudo-terminal `any`, hash-consed word module `W`, trie module `Trie`, packed integer `fact` encoding `(position, word, lookahead)`, low-priority queue `Q`, fact set `F`, edge table `E`, and exported `query`, `facts`, `edge_facts`, and `total_trie_size`.

## Control flow
Initialization constructs tries and seeds the queue with epsilon facts, using invariants tying lookahead assumptions to "solid" versus fragile states. The main loop extracts facts in nondecreasing word-length order. `F.register` deduplicates by `(position, first_symbol, lookahead)`. `new_fact` has two phases: extend current facts along known automaton transitions, and reinterpret a fact as proof that a production can reduce to yield a new nonterminal edge. `new_edge` then propagates consequences of newly discovered edges by combining them with previously known compatible facts.

## Dependencies
Relies on `Grammar`, `Default`, `Trie`, `Terminal.Word`, `LowIntegerPriorityQueue`, `MySet`, `Hashtbl`, and numerous automaton helpers such as `Lr1.transitions`, `has_default_reduction`, `has_reduction`, and `causes_an_error`.

## Integration points
`LRijkstra.ml` uses the exported `query` oracle to search minimal error-triggering paths. This module is analysis infrastructure rather than parser runtime code.

## Risks
The implementation is aggressively optimized and assertion-heavy, with packed-bit encodings and runtime assumptions about terminal count (`<= 256`) and word/trie identifier widths. It ignores the `error` token entirely. Performance and correctness both depend on subtle invariants over facts and trie states.

## Test/build signals
The file notes default `-noassert` compilation for performance. Verbose mode prints progress by word length and table sizes, which is the primary internal health signal. Successful downstream `LRijkstra` results validate the oracle externally.
