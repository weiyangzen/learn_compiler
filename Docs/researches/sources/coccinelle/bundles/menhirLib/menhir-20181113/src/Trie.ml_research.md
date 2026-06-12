# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/Trie.ml

## Purpose
This module builds trie-shaped summaries of LR(1) “stars”: all production RHS paths reachable from a state through outgoing nonterminal edges that can end in valid reductions.

## Important APIs/Data Structures
- `Make` produces an abstract `trie` type plus constructors/accessors.
- Each trie node stores `identity`, `source`, `current`, mutable `productions`, and mutable `transitions`.
- Internal helpers `can_reduce`, `reduction_path_exists`, `insert`, `star`, and `trivial` determine which branches are worth materializing.
- A global `InfiniteArray` maps integer identities back to trie nodes for compact encoding.

## Control Flow
The functor first defines automaton queries to test whether a production can reduce from a state and whether a full RHS path exists without using `error`. `star` starts from an empty trie for one source state and inserts branches for each production reachable through outgoing nonterminal edges. `stars` repeats this for every LR(1) state, records per-state sizes, and invokes the caller only on nontrivial tries. Encoding/decoding is just identity assignment backed by the global array.

## Dependencies
It uses `Grammar`, `Lr1`, `Default`, `Production`, `SymbolMap`, `TerminalMap`, `MenhirLib.InfiniteArray`, and `Stdcompat.compare`.

## Integration Points
The interface comments say this is used by `LRijkstra`, after the automaton and default reductions are fully constructed. The integer encoding is specifically a space-saving hook for downstream fact encoding.

## Risks
The implementation uses destructive construction and a dummy `Obj.magic` value to initialize the infinite array. Correctness depends on the prior `reduction_path_exists` filter, and many “should not happen” situations are enforced with assertions.

## Test/Build Signals
Good signals include: tries exclude dead branches suppressed by conflict resolution, zero-length productions can make a size-1 trie nontrivial, `encode`/`decode` round-trip, and `size`/`total_size` are only meaningful after `stars` has been executed.
